 프로그램은 SpringFrameWork 4.3.10 버전을 사용해서 만들었습니다.

1. 첫 접속시 login 처리

 home 웹페이지에 접속하기 위해서는 첫째로 로그인을 거치게 되고 로그인은 security-context.xml 안에 /login form을 정해두어 loginController가 해당 /login request를 받아 처리합니다 . 간단히 말하자면 SpringFrameWork가 만들어준 login Form이 아닌 사용자가 만든 login view로 이동하게 해줍니다. 사용자는 로그인 하기위한 id, password를 입력하게 되면 security-context.xml안에 service를 통해서 DB에 접근하여 로그인 정보가 맞는지 확인하고 맞게되면 요청했던 view로 이동하게 해줍니다.

2. 각각의 카테고리 선택시 처리

 이수학점조회 , 수강신청 , 수강신청 조회 카테고리를 선택하게 되면 선택시 미리 지정해두었던 url을 담은 request가 보내지게 되고 해당 request를 처리해주는 @RequsetMapping 어노테이션을 사용하여 선택한 카테고리마다 같은 컨트롤러가 다른 작업을 처리하도록 해두었습니다. 이때 이수학점Table과 수강신청했던 내용의 Table이 따로 필요했기에 각각의 카테고리 선택시 알맞은 DAO객체를 이용하여 DB에 접근하도록 해뒀습니다. 그리하여 첫이수학점 조회시 subjectService객체를 , 수강신청내역 조회시 enrolmentService객체를 사용하여 처리했습니다.
 수강신청내용 작성시 미리 지정해두었던 Min , Max ,Size, NotNull 어노테이션을 사용하여 사용자가 올바른 Data를 작성하고 전달할 수 있도록 유도하였습니다.

3. logout , login error

 첫 접속시 login 데이터가 잘못 전달이 될경우 Request에 파라미터값으로 error객체가 전달이 되며 해당 error 객체에 errorMsg를 담아 사용자에게 잘못된 login 데이터가 왔다고 알려주게 됩니다.
 login 후에 사용자는 logout을 선택하게 되면 다시 Requset 파라미터에 logout 객체가 전달이 되어 해당 logout객체를 통해서 처리가 가능하게 됩니다.