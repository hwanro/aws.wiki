![보안규칙](https://user-images.githubusercontent.com/130054865/236192015-6557ca4d-d338-4871-bf47-a71d458e1f3b.PNG)

에서 해당 내용으로 들어가서 EC2서버에 접속할 수 있는 http 주소를 받는다

![인바운드규칙](https://user-images.githubusercontent.com/130054865/236192024-43167b24-6de0-46a1-a7c7-2c947f835882.PNG)

![http 생성](https://user-images.githubusercontent.com/130054865/236192175-d77c8d9e-eaba-4b43-b681-e80a1dc10d91.PNG)
![anywher](https://user-images.githubusercontent.com/130054865/236192188-5736367e-355b-413e-90ed-989e64a07ffa.PNG)

다음과 같이 인바운드 규칙의 내용을 확인해서 만들게 되면 해당 IP주소를 통해서 EC2에 들어갈 수 있게 된다.

![해당페이지로 연결](https://user-images.githubusercontent.com/130054865/236192358-b4d99908-b571-4638-a47c-d837f58ba7bd.PNG)

이후 php를 이용해서 우분투 서버 내에 있는 인덱스 내용을 바꾸어본다.

![apache 다운](https://user-images.githubusercontent.com/130054865/236192443-423d98c1-a8ba-46ee-af85-58f200232efc.PNG)
![php다운](https://user-images.githubusercontent.com/130054865/236192451-663d3dd4-4cf9-4c5b-920c-7c014a8b7184.PNG)

우분투 서버에 아파치와 php를 다운로드한 후에 index.html의 내용을 바꿔보면


![index만들기](https://user-images.githubusercontent.com/130054865/236193042-0e0b5782-7f1c-4032-bf31-7a3dca2ec62b.PNG)

![indexhtml내용](https://user-images.githubusercontent.com/130054865/236192678-faf09eda-9831-47b5-9c33-c88e51ceccdd.PNG)

![만든 인덱스](https://user-images.githubusercontent.com/130054865/236192730-3d46aada-5525-4dd3-8ec3-e4aef2e54a34.PNG)

다음과 같이 hello, world라고 나오는 부분을 확인할 수 있다.

이후 index.php로 해당함수를 출력하는 파일을 만들어본다


![php로 인덱스 만들기](https://user-images.githubusercontent.com/130054865/236192881-dca2a6d6-913a-4d06-b6d3-afd0c4a338ae.PNG)

![indexhtml내용](https://user-images.githubusercontent.com/130054865/236192892-04e2abd0-0ece-43c0-b1b5-b0577ca25ca0.PNG)

![indexphp홈페이지](https://user-images.githubusercontent.com/130054865/236192901-2289a33c-6580-468f-803d-ec96429178ee.PNG)

![index만들기](https://user-images.githubusercontent.com/130054865/236193042-0e0b5782-7f1c-4032-bf31-7a3dca2ec62b.PNG)
