## 이미지 업로드 방식

개발 초기에는 S3에 이미지를 업로드하는 기능을 `MutilpartFile`을 활용하여 구현하였습니다.

해당 방식 말고 `Stream`, `Pre-Signed URL` 방식으로 이미지 업로드하는 방식을 직접 도입하였고 테스트를 진행하고 비교하였습니다.
<hr>
<h3>1. 각각의 방식의 장단점</h3>

방식 | MultipartFile | Stream | Pre-Signed URL
-- | -- | -- | --
장점 | - 편리한 File 인터페이스 제공<br> - 서버에서 파일 전처리 가능<br> - 메모리 사용 최적화 | - 임시 디스크에 저장하지 않고 스트림  바로 처리<br> - 서버 부하 상대적으로 적음 | - 서버 부하 없음<br> - 대용량 파일 분할 업로드 가능
단점 | - 서버에 부하 발생<br> - 디스크 I/O 발생 | - 네트워크 환경에 민감함<br> - 동시요청 성능이 좋지 않음<br> - 서버에서 파일 전처리 불가능 | - 다소 복잡한 로직<br> - S3에 의존적

<hr>

<h3>2. 성능 테스트</h3>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/85dcfb05-fe12-4bc0-8208-52aca4656f24">
<br>

> 💡실제로 1GB 용량의 파일을 업로드 하는데 걸리는 시간과 힙 메모리 사용량을 포스트맨과 스카우터로 측정을 하였습니다.

<br>

방식 | MultipartFile | Stream | Pre-Signed URL
-- | -- | -- | --
처리 속도 | 32s | 25.98s | 23.89s
Heap 사용량 | 약 500mb | 약 300mb | 약 70mb
<br>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/18ef5986-7c82-44ae-9b64-d557dbf5554e">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/20d883fc-10ed-413d-b27f-acadaf9e6563">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/576aa692-e9a0-4993-a13d-6c4d65872456">
<br>
<br>

**Pre-Signed URL의 힙 메모리 사용량을 살펴보면 서버에 부하가 전혀 없는 것을 확인할 수 있습니다.**
<!-- notionvc: 33b6173c-39e7-4885-8311-4b0b262ae635 -->

***

## 이미지 리사이징 & 확장자 변경

사용자마다 업로드 이미지의 사이즈가 다를 수밖에 없습니다. 서비스를 제공할 때 해당 이미지를 그대로 사용한다면 크기가 각각 다른 이미지를 제공하여 UX가 매우 낮아질 것입니다.

또한 PNG, JPEG 같은 확장자 파일은 용량이 매우 큽니다. 보통 200~300KB 크기인데 서비스를 계속 지속하다 보면 이러한 용량 차이가 매우 큰 트래픽 발생 차이로 연결될 테고 비용이 그만큼 증가할 것입니다.

따라서 `AWS Lambda@Edge`를 활용하여 `Serverless` 방식으로 해당 이슈를 해결 하였습니다.
- 확장자에 따른 용량 비교 PNG 222KB VS WebP 59KB
<img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/fcd643dc-5126-4fcb-a065-c18ffb77bdfc" />
<img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/5d3d2035-59a7-4233-921e-828238194459" />



---

### 1. CND 도입

`Lambda@Edge`를 `CDN`에 배포하고 S3에서 이미지를 가져오는 것이 아니라 저장만 하고 CDN에 `캐싱` 하는 방식을 선택했습니다.
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/45793a81-52e0-41f0-a350-a2254d7652ea" />
<br> 


`CDN`을 생성할 때 캐싱 정책의 `쿼리 파라미터 옵션`을 추가하여 `리사이징` 및 `확장자 변환`을 하도록 설정하였습니다.
 
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/1967b199-e434-485c-a2f5-478dd971b917" />

---

### 2. Lambda@Edge 생성 및 배포

`Lambda@Edge`를 생성 하여 CDN의 원본 응답 과정에 배포를 진행 하였습니다. 


<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a04a58ec-2f26-46d3-b8d8-6a7c9baef354" />

```jsx
// 함수 일부 코드
export const handler = async (event, context, callback) => {
  const response = event.Records[0].cf.response;
  const request = event.Records[0].cf.request;

  console.log(`Response status code: ${response.status}`);

  if (response.status === "404" || response.status === "403") {
    try {
      const { BUCKET, originalKey, resizedKey, resizeOptions } =
        parseRequest(request);

      const originalImage = await fetchOriginalImage(BUCKET, originalKey);
      if (!originalImage) {
        console.error("S3 에서 원본 이미지를 찾을 수 없음:", originalKey);
        return callback(null, response);
      }

      const resizedImage = await resizedImage(originalImage, resizeOptions);

      return buildSuccessResponse(
        callback,
        response,
        resizedImage,
        resizeOptions.format
      );
    } catch (err) {
      console.error("이미지 처리중 오류 발생:", err);
      return callback(null, response);
    }
  }
};
```

- CDN은 글로벌 컨텐츠이기 때문에 Lambda@Edge는 `버지니아 북부` 리전에서 생성

---

### 3. 결론
**Pre-Singed-Url & CDN 도입해서 처리 속도 향상 및 이미지 업로드로 인한 서버의 부하를 0% 감소시킬 수 있었습니다.**

**또한 이미지 용량 절감으로 트래픽 감소 & 일관된 크기 이미지 제공으로 UX 증가를 할 수 있었습니다.**

- 1GB 파일 기준 32S → 24S 33% 처리 속도 향상
- PNG 222KB → WebP 59KB 70% 용량 감소



<img width="500" alt="image" src="https://github.com/user-attachments/assets/04b584a7-a800-4d13-b08d-97a538fb8b9a" />
<br>
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c1caa007-81d0-4513-a013-0f919d6b35d5" />