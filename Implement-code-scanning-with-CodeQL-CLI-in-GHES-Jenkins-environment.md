目的  
[GHES(Javaリポジトリ)-Jenkins環境](https://github.com/macnica-networks/demo/issues/1#issue-949306117) に CodeQL CLI によるコードスキャンを組み込む  

結果の構成  
[こちら](https://github.com/macnica-networks/demo/blob/main/GHAS_Test_Env_Ver2.pdf)

手順  
■コードスキャンにCodeQL CLIを利用する方法について  
https://docs.github.com/en/enterprise-server@3.1/code-security/secure-coding/using-codeql-code-scanning-with-your-existing-ci-system/installing-codeql-cli-in-your-ci-system#about-using-the-codeql-cli-for-code-scanning  


⓪GitHub Advanced Security の有効化  
https://docs.github.com/en/enterprise-server@3.1/admin/advanced-security/enabling-github-advanced-security-for-your-enterprise


①CodeQL CLI ダウンロード・セットアップ  
https://docs.github.com/en/code-security/secure-coding/using-codeql-code-scanning-with-your-existing-ci-system/installing-codeql-cli-in-your-ci-system#setting-up-the-codeql-cli-in-your-ci-system

> $ wget https\://github.com/github/codeql-action/releases/latest/download/codeql-bundle-linux64.tar.gz  
> $ tar -xvzf ../codeql-bundle-linux64.tar.gz


②セットアップテスト
> /＜extraction-root＞/codeql/codeql resolve qlpacks


③GHEへのアクセストークン設定  
https://docs.github.com/en/enterprise-server@3.1/code-security/secure-coding/using-codeql-code-scanning-with-your-existing-ci-system/installing-codeql-cli-in-your-ci-system#generating-a-token-for-authentication-with-github-enterprise-server


■CIシステムへのCodeQL CLIの構成  
https://docs.github.com/en/enterprise-server@3.1/code-security/secure-coding/using-codeql-code-scanning-with-your-existing-ci-system/configuring-codeql-cli-in-your-ci-system


--- 以下チェックアウトしたプロジェクトのルートで実行 ---


④コンパイル言語用のデータベースの作成  
https://codeql.github.com/docs/codeql-cli/creating-codeql-databases/#creating-databases-for-compiled-languages

例）  
> ant: codeql database create java-database --language=java --command='ant -f build.xml'  
> Gradle: codeql database create java-database --language=java --command='gradle clean test'

※プロジェクト毎に名称（引数３番目のjava-database）を付けてコマンド入りで作成  
--source-rootでプロジェクトのルートを別途指定可


⑤データベースの分析  
https://docs.github.com/en/enterprise-server@3.1/code-security/secure-coding/using-codeql-code-scanning-with-your-existing-ci-system/configuring-codeql-cli-in-your-ci-system#analyzing-a-codeql-database

例）  
> codeql database analyze /codeql-dbs/example-repo  \  
>     javascript-code-scanning.qls  
>     --format=sarifv2.1.0 --output=/temp/example-repo-js.sarif  
※qls はクエリ

トラブルシューティング：[fatal error](https://github.com/macnica-networks/demo/issues/1#issuecomment-883893508)  


⑥結果をGHEにアップロード  
https://docs.github.com/en/enterprise-server@3.1/code-security/secure-coding/using-codeql-code-scanning-with-your-existing-ci-system/configuring-codeql-cli-in-your-ci-system#uploading-results-to-github-enterprise-server

例）
> echo "$UPLOAD_TOKEN" | codeql github upload-results --repository=<repository-name> \  
>       --ref=<ref> --commit=<commit> --sarif=<file> \  
>       --github-url=<URL> --github-auth-stdin  

トラブルシューティング：  
* [sarifファイルが無い](https://github.com/macnica-networks/demo/issues/1#issuecomment-883923586)  
* fatal error([SunCertPathBuilderException](https://github.com/macnica-networks/demo/issues/1#issuecomment-884025415)、[SSLPeerUnverfiedException](https://github.com/macnica-networks/demo/issues/1#issuecomment-887558440))  
* [REASON: 403: Forbidden](https://github.com/macnica-networks/demo/issues/1#issuecomment-889549365)
