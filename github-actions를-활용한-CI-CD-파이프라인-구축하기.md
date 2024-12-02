[노션 링크](https://cookie-lentil-cdb.notion.site/github-actions-CI-CD-099849fc22644a9782117d81c2126806?pvs=4)


## 🚀 도전 목표

1. **CI/CD 파이프라인을 구축을 위해 적절한 자동화 도구 선택**
    
    일정 내에서 빠른 학습과 적용이 가능하면서도 프로젝트에 적합한 자동화 도구를 선택하는 것을 목표로 삼았습니다. 프로젝트 연동성이 뛰어나고 초기 시도에 적합한 선택을 하는 것이 목표였습니다.
    
2. **수동 배포 경험을 바탕으로 백엔드 CI/CD 파이프라인 구축**
    
    수동 배포 경험을 바탕으로 백엔드 CI/CD 파이프라인 구축을 목표로 삼았습니다. develop에 push가 발생했을 때, E2E 테스트를 진행하고 자동으로 배포되는 한 흐름을 구축하고자 했습니다. 
    

---

### 💡 핵심 과정 및 결과

**you-Quiz에서는 둘 중 어떤 것을 선택할 것인가?**

**: Github Actions 선택 ✔️**

1. GitHub와의 뛰어난 연동성
    
    프로젝트가 GitHub에서 관리되고 있으므로 GitHub Actions는 별도의 설정 없이도 자연스럽게 통합이 가능하다고 판단했습니다.
    
2. 설정의 간소화
    
    Jenkins는 설정 과정이 복잡하고 초기 세팅에 많은 시간이 소요됩니다. 반면, GitHub Actions는 YAML 파일을 기반으로 간단하고 직관적으로 워크플로우를 정의할 수 있어 초기 도입에 적합하다고 판단했습니다.
    
3. 학습 곡선의 차이
    
    Jenkins는 학습에 상당한 시간이 요구될 것으로 예상되었고, 제한된 프로젝트 일정 내에서 CI/CD를 구현하기 위해서는 빠르게 학습 가능한 GitHub Actions가 더 효율적이라고 판단했습니다.
    
4. 충분한 기본 기능 제공
    
    GitHub Actions는 CI/CD에 필요한 기본 기능을 제공하며, 현재 프로젝트의 요구 사항을 충족하는 데 충분한 기능을 갖추고 있었습니다. Jenkins의 고급 기능까지는 필요하지 않아 GitHub Actions가 적합한 선택이었습니다.
    

<br/><br/>

**Github Actions, Docker, nCloud를 사용한 CI/CD**

프로젝트 적용 전 테스트 CI/CD 파이프라인 구축 과정

[테스트 CI/CD 파이프라인 구축 과정 보러가기](https://www.notion.so/CI-CD-1346ed08ba35807cbe59f3991a3b4482?pvs=21) 

<br/>

위의 과정을 통해 실제 프로젝트에 구현된 백엔드 CI/CD 코드

```yaml
name: develop 브랜치에서 백엔드 CI/CD 파이프라인 테스트

on:
  push:
    branches:
      - 'develop'
    paths:
      - 'packages/server/**'
  workflow_dispatch:

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: 소스 코드 불러오기
        uses: actions/checkout@v4

      - name: Node.js 설정
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: BE 의존성 설치
        run: yarn install

    # e2e 테스트 추가 후 설정 예정
    #   - name: BE e2e 테스트 실행
    #     run: yarn test:e2e
    #     working-directory: packages/BE

  build-and-deploy:
    runs-on: ubuntu-latest
    needs: build-and-test
    if: success()

    steps:
      - name: Github Actions Public IP 가져오기
        id: ip
        run: |
          PUBLIC_IP=$(curl -s https://ifconfig.me)
          echo "::set-output name=public_ip::$PUBLIC_IP"

      - name: NCP CLI 설치 및 자격 증명
        run: |
          cd ~
          wget https://www.ncloud.com/api/support/download/5/65
          unzip 65
          mkdir ~/.ncloud
          echo -e "[DEFAULT]\nncloud_access_key_id = ${{ secrets.NCP_ACCESS_KEY_ID }}\nncloud_secret_access_key = ${{ secrets.NCP_SECRET_ACCESS_KEY }}\nncloud_api_url = ${{ secrets.NCP_API_URL }}" >> ~/.ncloud/configure

      - name: Github Actions IP를 ACG, ACL 규칙에 추가
        run: |
          chmod -R 777 ~/cli_linux
          cd ~/cli_linux
          ./ncloud vserver addAccessControlGroupInboundRule --regionCode KR --vpcNo ${{ secrets.NCP_VPC_ID }} --accessControlGroupNo ${{ secrets.NCP_AGC_ID }} --accessControlGroupRuleList "protocolTypeCode='TCP', ipBlock='${{ steps.ip.outputs.public_ip }}/32', portRange='${{ secrets.SSH_PORT }}'"
          ./ncloud vpc addNetworkAclInboundRule --regionCode KR --networkAclNo ${{ secrets.NCP_ACL_ID }} --networkAclRuleList "priority='${{ secrets.NCP_ACL_PRIORITY}}', protocolTypeCode='TCP', ipBlock='${{ steps.ip.outputs.public_ip }}/32', portRange='${{ secrets.SSH_PORT }}', ruleActionCode='ALLOW'"

      - name: NCP 서버에 SSH로 접속 후 배포
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.NCP_SERVET_HOST}}
          username: ${{ secrets.NCP_SERVER_USERNAME}}
          password: ${{ secrets.NCP_SERVER_PASSWORD}}
          port: ${{ secrets.NCP_SERVER_PORT}}
          script: |
            cd ${{ secrets.TEST_DIRECTORY_PATH }}
            git switch develop
            git pull origin develop

            docker build -f Dockerfile.be -t you-quiz-be-test .
            docker image prune -f

            docker stop you-quiz-be-test || true
            docker rm you-quiz-be-test || true

            docker run -d --name you-quiz-be-test --env-file ./packages/server/.env -p 80:3000 you-quiz-be-test

      - name: Github Actions IP를 ACG, ACL 규칙에서 삭제
        if: ${{ always() }}
        run: |
          chmod -R 777 ~/cli_linux
          cd ~/cli_linux
          ./ncloud vserver removeAccessControlGroupInboundRule --regionCode KR --vpcNo ${{ secrets.NCP_VPC_ID }} --accessControlGroupNo ${{ secrets.NCP_AGC_ID }} --accessControlGroupRuleList "protocolTypeCode='TCP', ipBlock='${{ steps.ip.outputs.public_ip }}/32', portRange='${{ secrets.SSH_PORT }}'"
          ./ncloud vpc removeNetworkAclInboundRule --regionCode KR --networkAclNo ${{ secrets.NCP_ACL_ID }} --networkAclRuleList "priority='${{ secrets.NCP_ACL_PRIORITY}}', protocolTypeCode='TCP', ipBlock='${{ steps.ip.outputs.public_ip }}/32', portRange='${{ secrets.SSH_PORT }}', ruleActionCode='ALLOW'"

```

<img width="1050" alt="스크린샷 2024-12-03 오전 3 06 12" src="https://github.com/user-attachments/assets/3a9074be-8737-4248-833f-abd28d7f84eb">

<br/><br/>

### 🔎 개선 사항

1. E2E 테스트 미구현 상태
    
    현재 CI 파이프라인은 구현되었으나, E2E 테스트가 존재하지 않아 테스트가 실행되지 않는 상태입니다.
    
    이후 리팩토링 및 프로젝트 개선 과정에서 백엔드 테스트 코드를 작성하여 CI 파이프라인의 신뢰성을 강화하는 작업이 필요합니다.
    
2. SSH 비밀번호 인증 방식의 보안 문제
    
    NCP 서버에 SSH로 접속할 때 비밀번호 인증을 사용하는 것은 보안적으로 취약하다고 판단됩니다.
    
    이를 개선하기 위해 비밀번호 기반 인증을 비활성화하고, SSH 키 페어 기반 인증 방식으로 전환하는 작업이 필요합니다.
    
3. 수동 배포 과정의 자동화 필요성
    
    현재는 NCP 서버에서 `git clone`과 `.env 파일` 설정과 같은 기본 세팅 작업을 수동으로 처리하고 있습니다.
    
    모든 배포 과정을 완전 자동화하여 배포 효율성을 높이는 방향으로 개선해나갈 필요가 있습니다.
    
4. NCP CLI 외의 대안 학습 필요성
    
    현재 NCP CLI를 활용해 작업하고 있지만, 더 효율적이고 안정적인 방법이 있을 가능성을 고려하고 있습니다.
    
    추가 학습을 통해 대안을 모색하고, 배포 과정의 최적화를 목표로 개선해나가고자 합니다.