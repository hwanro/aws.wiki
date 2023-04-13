일반 유저 밖의 무언가를 쓰거나 그런 경우 루트 유저

sudo = 우분투 유저에서 잠깐 루트 권한을 빌릴 때 사용

su = 유저를 바꾸겠다 

root 에서 exit 하면 로그아웃됨

ls = 자기가 가지고 있는 걸 보여줌

cd ~ = 홈 디렉토리

cd / = 최상위 디렉토리

touch = 빈 파일을 만듬

mkdir = 디렉토리를 만듬

mv '파일명' '디렉토리 경로' = 파일명을 해당 디렉토리로 이동

mv '파일명' '파일명' = 파일명을 해당 파일명으로 변경

cp '파일명' = 해당 파일명을 복사

절대 경로 /home/ubuntu/dir1

상대경로
현재 /home/ubuntu에 있는 상태에서
./dir1

현재 경로에서
cd ~/dir1

상위 디렉토리는 ../ 로 이동가능

cat file1 = 화면에 file1이 디스 플레이

cat file1 > file2 = file1의 내용을 file2에 덮어쓰고 보여줌

cat file1 >> file2 = file1의 내용을 file2에 이어서 씀

vi file

특정 문자열이 들어가있는 파일이름을 찾고 싶을 때
*grep 
find
ps -ef

kill = 프로세스를 죽임

rwx
chmod


ex) grep file *.txt

grep -H file *.* 
파일 텍스트도 같이 나옴
![1](https://user-images.githubusercontent.com/130054865/231748294-46710b42-b946-4249-a4b7-07719b80ce1d.PNG)
![2](https://user-images.githubusercontent.com/130054865/231748300-5d37a655-2aa2-4a54-942a-06fcf803ed29.PNG)
![3](https://user-images.githubusercontent.com/130054865/231748303-212808d4-803b-4f1a-96b3-4f4f5ff77bd3.PNG)
![4](https://user-images.githubusercontent.com/130054865/231748307-4ff3688e-7649-44e5-ac07-22ab3c764048.PNG)
![5](https://user-images.githubusercontent.com/130054865/231748312-ce5985c0-1d90-4969-a19e-7268fb4d90c2.PNG)
![6주차 내용](https://user-images.githubusercontent.com/130054865/231748313-f3d1a285-c416-4091-9de8-ca13ea6f1f81.PNG)
![file2](https://user-images.githubusercontent.com/130054865/231748317-8425a058-2f08-4f44-b438-629626dcc654.PNG)
![file3](https://user-images.githubusercontent.com/130054865/231748320-11984317-4d2b-401d-821b-79d796541804.PNG)
![file3에 file1 이어쓰기](https://user-images.githubusercontent.com/130054865/231748322-e982d359-cff8-44c0-8d03-aa8608709450.PNG)
