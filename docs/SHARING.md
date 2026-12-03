# 릴스별 전용 페이지 공유

아래는 **병합·배포 후 사용할 예정 링크**입니다. 실제 Cloudtype에서 새 동작은 미확인입니다. 운영 주소는 사용자가 제공한 기존 주소이며 바꾸지 않습니다.

| ID | 제목 | 원본 파일 | 예정 링크 |
| --- | --- | --- | --- |
| responsibility | 권한에 책임이 뒤따릅니다 | public/videos/responsibility.mp4 | https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=responsibility |
| essence | 본질을 훼손마세요 | public/videos/offering.mp4 | https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=essence |
| prayer | 누가 매일 나오라고 합니까? | public/videos/example.mp4 | https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=prayer |
| sinsamo | 우리 교회에 무슨 일이 일어나고 있을까요? | public/videos/sinsamo.mp4 | https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=sinsamo |

각 링크에는 해당 영상 한 편만 표시합니다. 다른 릴스 이동·목록·홈 링크가 없습니다. 기본 주소 /에서만 공개한 여러 영상을 볼 수 있습니다. 기본 화면의 스크롤은 주소를 개별 링크로 바꾸지 않으므로 새로고침 후에도 기본 화면을 유지합니다.

사용자 선택에 따라 세 전용 페이지를 미리 공개하고 17·19·21일에 링크만 발송합니다. 이번 설정은 세 편 모두 published=true입니다. 실제 운영 공개 범위는 프록시 CONNECT 403으로 확인하지 못했습니다. 공개 설정과 발송일은 다릅니다. 날짜만으로 자동 공개하지 않습니다. 파일 접근도 순차 제한하려면 발송 전 published=false로 제외하고 발송일에 수동 변경·병합·배포해야 합니다. 이미 인터넷에 공개된 파일의 회수나 비밀 유지를 보장하지 않습니다.

## 문자 발송 예시

일반 SMS는 숨겨진 링크 대신 문구와 실제 URL을 줄바꿈해 보냅니다. 전송 전 사용자가 배포 후 실제 재생을 확인해야 합니다.

    17일 — 권한과 책임에 관한 릴스입니다.
    https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=responsibility

    19일 — 목적헌금의 본질에 관한 릴스입니다.
    https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=essence

    21일 — 예배와 사역 참여에 관한 릴스입니다.
    https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=prayer

새 영상을 제공받으면 고유 reel_id를 추가해 같은 주소 형식을 사용합니다. 기존 링크의 ID나 연결 파일은 바꾸지 않습니다. 목적헌금 원본에서 십일조 장면은 확인되지 않았으며 내용을 추가·편집하지 않았습니다.

## 신사모 릴스 배포 후 확인

`신사모_릴스.mp4` 원본은 `public/videos/sinsamo.mp4`에 보관합니다. 기존 세 편 다음에 공개되도록 설정했습니다. 새 영상 등록은 README의 영상 교체·새 영상 추가 절차를 따릅니다.

PR을 수동 병합하고 기존 Cloudtype 배포를 마친 뒤, 새 링크를 새 탭에서 열어 한 편만 표시되는지 확인합니다. 새로고침 후에도 같은 영상이 표시되는지 확인하고, 포스터가 보이고 실제로 재생되면 아래 문구를 보냅니다.

    신사모에서 「우리 교회에 무슨 일이 일어나고 있을까요?」 영상을 공유합니다.
    https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=sinsamo

## 다섯 번째 릴스 · 우리가 사랑하는 교회

| 항목 | 값 |
| --- | --- |
| ID | `fundraising` |
| 원본 보관 경로 | `public/videos/fundraising.mp4` |
| 포스터 경로 | `public/posters/fundraising.jpg` |
| 영상 | 55.541667초, 576 × 720, H.264, AAC 오디오 포함, 1,955,727바이트 |
| 원본 SHA-256 | `b2603bb7d7e0a9d2bc08b01416e79d9b0f448af17617b9877399459d5166f6e4` |

수동 병합 및 Cloudtype 배포 후 기본 주소에서 기존 네 편 다음에 새 영상이 보이는지 확인합니다. 아래 전용 주소는 PC와 휴대전화에서 직접 열어 포스터와 재생을 확인합니다. 새로고침하거나 위아래로 스와이프해도 같은 영상 한 편만 표시되는지 확인합니다. 기존 네 전용 링크도 각각 열어 해당 영상이 재생되는지 확인합니다.

배포본 확인 시 같은 호스트의 `/posters/fundraising.jpg`가 `image/jpeg`로, `/videos/fundraising.mp4`가 `video/mp4`로 응답하는지 확인합니다. 받은 MP4의 SHA-256을 위 값과 비교하고 `Range: bytes=0-1023` 요청에 HTTP 206이 오는지 확인합니다.

### 모금 안내 문자 초안

    성도님들께 모금 안내 영상을 공유합니다. 교회 회복을 위한 법적 대응에 필요한 비용을 함께 마련하고자 합니다. 참여는 각자의 형편과 뜻에 따라 자율적으로 결정해 주세요.
    https://port-0-laity-shorts-mv4itaiva5851d33.sel3.cloudtype.app/?reel=fundraising

발송 전 기존 문자에 사용한 수신 거부 안내를 그대로 마지막 줄에 붙입니다. 저장소에서 기존 문구를 확인할 수 없으므로 실제 발송본에서 복사합니다.
