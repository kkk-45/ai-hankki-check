AI 한끼체크 웹사이트 파일

구성
- index.html: 웹사이트 화면 및 분석 기능
- model/: Teachable Machine TensorFlow.js 모델 파일

실행
웹사이트는 모델 파일을 불러오기 위해 HTTP/HTTPS 서버에서 실행해야 합니다.
index.html을 파일 탐색기에서 더블클릭해 file://로 열면 모델 로딩이 차단될 수 있습니다.

배포
GitHub Pages 등 정적 웹 호스팅에 ai_hankki_check_site 폴더 안의 index.html과 model 폴더 전체를 함께 올리세요.
모델 파일을 포함한 공개 저장소는 누구나 다운로드할 수 있으므로 개인정보나 비밀키를 넣지 마세요.

주의
AI 예측 확률은 실제 영양소 함량이나 분류 정확도가 아닙니다. 사진에 보이는 식사 구성에 대한 모델의 예측값입니다.
