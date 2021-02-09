# CI
- CIとは、継続的インテグレーション(Continuous Integration)の略である。
- CIでは主に文法チェックやテストコードの実行、buildなどを自動で行う
# CD
- 継続的デリバリー(Continuous Delivery)略
- CDでは,docker imageの作成、dockerhubへのpush,deploy作業などを行う


## CI/CDが実行されるタイミング
- CI(lint, test)
  - ブランチに対してpushされたタイミング
  - (docker imageのbuild、dockerhubにdocker imageのpush)
- CD(deploy)
  - staging環境へのデプロイ
    - releaseブランチが作成されたタイミング
  - 本番環境へのデプロイ 
    - masterブランチにマージされたタイミング