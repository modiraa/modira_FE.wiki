# 요구사항
font의 용량을 줄여 초기 로딩시간을 줄이고, 이를 통하여 사용자의 이탈을 막기 위함 
![Untitled](https://user-images.githubusercontent.com/107843412/195474475-278b9637-8534-434b-a2f6-6c9d0dd2362c.png)  
###### 출저: 구글 리서치 자료 (유저이탈가능성)

![Untitled (2)](https://user-images.githubusercontent.com/107843412/195476558-9807af1a-2d48-4dfb-92a8-6669f6b4a58d.png)

# 해결과정  
![Untitled (3)](https://user-images.githubusercontent.com/107843412/195476825-917adefd-ad9d-4852-8cc4-0596728aa806.png)  
- font format 축소  
woff2의 경우 woff 보다 브라우저의 호완성이 작고, 압축효율이 30%~50%좋다는 특성이 있  
음. 회의결과 초기런칭 단계에서 mac과 ios의 safari 이용자의 폰트 스타일 미적용으로 인한  
유저이탈율 보다 초기로딩 속도에 따른 이탈율이 더 크다고 생각하여 woff2만으로 지원결정.  
추후 서비스가 커진다면 font format 확장에 대하여 다시 논의  

- font subset  
font subset은 font내에서 필요한 글자에만 font를 적용하는 방법 subset을 하기전 한글의 글  
자 수 11,172자로 불필요한 font적용이 있다고 판단. 2,350자를 지원하는 font subset을 만들  
기 위하여 서브셋폰트메이커,woff2 convert를 이용하여 파일용량을 현저히 줄임.

기존  4950kb*5⇒422kb*5

# 결과
![Untitled (4)](https://user-images.githubusercontent.com/107843412/195477259-3efd0839-da04-4672-aacd-9024cc9658ab.png)

용량의 경우 기존 3.8MB*5⇒422KB*5로 90%의 경량화를 이룸  

network fast3g기준 기존 작업창에 존재하던 1.8min이라는 Type:font 작업이 사라짐  

작업이 왜 사라졌는지 정확한 이유는 알 수 없지만, 1.8min에서 최소 초단위로 줄어 든 효과를 확인할 수 있음  
