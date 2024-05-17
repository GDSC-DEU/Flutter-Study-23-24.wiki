popUntil
첫번재 라우트까지 이동하고, 그 외의 화면들은 종료합니다. (첫 화면으로 가고 싶을 때 사용)

>> Navigator.of(context).popUntil((route) => route.isFirst)


pushAndRemoveUntil
특정 화면으로 이동하고, 기존에 있는 화면을 모두 제거합니다. (페이지 이동할 때 쌓인 페이지 다 지우고 이동하고 싶을 때 사용)

>> Navigator.of(context).pushAndRemoveUntil(MaterialPageRoute(builder: (context) =>
    LoginScreen()), (Route<dynamic> route) => false),