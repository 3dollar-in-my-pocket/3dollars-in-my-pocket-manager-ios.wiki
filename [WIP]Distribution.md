# Distribution
가슴속 3천원 iOS 프로젝트는 두가지 배포 플랫폼을 사용하고 있습니다.
- 개발버전 테스트 배포 👉 Firebase App Distribution
- 프로덕션버전 배포 👉 Appstore Connect

## 1. Firebase App Distribution(개발버전 배포)
### 1-1. AdHoc Archive
- 개발서버에 붙은 버전으로 배포를 해야하기 때문에 아카이브 환경설정을 Debug로 변경해줍니다.
  - Project에서 Edit Scheme 선택  
![image](https://user-images.githubusercontent.com/7058293/211018454-d6d9b222-0abd-45ef-bd87-1c9ca7a1fac1.png)
  - Archive에서 Build Configration을 Debug로 변경  
![image](https://user-images.githubusercontent.com/7058293/211018666-9dce8a44-cee1-4b5a-a934-0e37e5cb2c74.png)
  - 설정 후, Archive -> Distribute App 진행!
  - Distrubution method는 `Adhoc`으로 설정해주세요.  
![image](https://user-images.githubusercontent.com/7058293/211019064-633a9f36-521e-46f8-bb8e-c98d8e52637b.png)
  - Certificated는 이전에 설치해둔 인증서를 선택해주세요. (인증서가 보이지 않는다면 여기에서 설정하고 오세요!)  
![image](https://user-images.githubusercontent.com/7058293/211019280-eb2b9a8b-28f7-4486-83ba-4c54b95be804.png)
  - 나머지 단계들은 모두 설정 변경 없이 Next누르면서 진행 후, Export

### 1-2. Firebase App Distribution 업로드
- Export된 폴더의 .ipa파일을 [Firebase App Distribution](https://console.firebase.google.com/u/0/project/dollars-manager-dev/appdistribution/app/ios:com.macgongmon.-dollar-in-my-pocket-manager-dev/releases)에 업로드해주세요.  
![image](https://user-images.githubusercontent.com/7058293/211019486-f33a94a6-1caf-4737-b551-80ea16e6ed52.png)
- 테스터 그룹은 iOS만 설정해주시면 됩니다.  
![image](https://user-images.githubusercontent.com/7058293/211019700-0215b853-ea3c-4641-8dc4-4b2306667008.png)
- 출시 노트는 별도로 작성할 필요 없습니다.

