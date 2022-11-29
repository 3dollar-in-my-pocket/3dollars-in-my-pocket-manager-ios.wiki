# 인증서 관리
가슴속 3천원 iOS 프로젝트는 fastlane match를 통해 인증서를 관리하고 있습니다.

## 1. 인증서 레포 초대 받기
- 인증서가 들어있는 레포는 Private로 되어있으며, Owner의 초대를 먼저 받아야 합니다.
- 권한이 없다면 Owner에게 문의 부탁드립니다.

## 2. Github AccessToken 생성
- fastlane에서 사용할 수 있는 Github AccessToken을 생성합니다.
- [해당 문서](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)를 참고해서 생성해주세요!
- 생성한 토큰은 생성 직후에만 토큰이 보이므로 잘 기록해주세요!

## 3. Fastfile 파일에 정보 수정
- 본인 권한을 사용해 인증서를 받아오기 위해 `Fastfile`에 `ENV['MATCH_GIT_BASIC_AUTHORIZATION']` 와 `ENV['MATCH_USERNAME']` 값을 알맞게 수정해주세요.
- 해당 파일의 주석을 참고하여 작성할 수 있습니다.

## 4. fastlane 설치 및 실행
- fastlane 설치는 [링크를](https://docs.fastlane.tools/getting-started/ios/setup/) 참고해주세요
- 설치 후, `fastlane match_full` 명령어를 사용하면 개발 인증서와 릴리즈 인증서를 모두 받을 수 있습니다.
- 중간에 암호를 요구하는 과정이 나올 수도 있는데, 암호는 저희 공용 노션에 기록되어있으니 참고해서 적어주시면 됩니다.

![image](https://user-images.githubusercontent.com/7058293/204457680-ec85f907-616b-4108-be43-07c53635b066.png)
