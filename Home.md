
<3주차 과제 보고서 1591034 최재혁>


프로젝트 설명에 앞서 제 노트북에서 lombok이 설치가 계속 안되어서 getter setter 함수등을 만들어서 프로젝트 완성하였습니다.
다음 시간 때까지 다시 재설치하여 lombok 설치가능한 환경 구축해오겠습니다.

프로젝트에 들어가면서 만든 파일들은 DoRegister.java와 registerForm.jsp 와 registerSuccess.jsp입니다.
registerForm에서 만들어진 폼에다가 데이터들 id,password,gender,name,email을 입력하면 post방식을 통해 DoRegister로 이동하여 post를 받는 식으로 설정하였습니다. 
입력한 인자들 값을 받고서 customer 객체에 입력되는 형식을 진행하였습니다. id값을 받고서 무엇인지 찾아내고 addInfo 메서드를 만들어서 id값에 password, email, gender, name 값들을 추가적으로 입력해주는 형식을 사용하였습니다. 성공적으로 저장이 된다면 DoRegister.java에서 registerSuccess.jsp로 이동하여 페이지를 보여주고 그걸 통하여 &{customer.id} 등 다른 부가적인 정보들도 registerSuccess.jsp에서 가져와서 출력하도록 설정하였습니다.
이 정보들을 통해 loginForm에서도 로그인을 통해 DoLogin.java에서 로그인 성공을 확인하고 loginSuccess.jsp로 넘어가는 것 확인하였습니다.

감사합니다.