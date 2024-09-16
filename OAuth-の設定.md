FjordContributions で使用している GitHub 認証を利用可能にする設定手順です。

以下の手順を参考に `Client ID` と `Client Secret` を生成し、プロジェクトに保存してください。

## 手順

### 1. GitHub 認証を行うアプリ ( FjordContributionsの開発環境 ) を新規登録する

[Register a new OAuth application](https://github.com/settings/applications/new) へアクセスし、以下の項目を埋めて `Register Application` をクリックします。

- Appilication Name

  基本的には何でも良いですが、リンクさせるプロジェクト名と同じ名前にすると削除する際の目印となって便利だと思います。

- Homepage URL

  `http://localhost:3000` と入力してください。

- Authorization callback URL

  `http://localhost:3000/auth/github/callback` と入力してください。

#### 入力例

<a href="https://github.com/user-attachments/assets/7e4a4d95-d711-44d6-961f-6505fcd058fb" >
  <kbd>
    <img src="https://github.com/user-attachments/assets/7e4a4d95-d711-44d6-961f-6505fcd058fb" width="700"　/>
  </kbd>
</a>

<br />
<br />

### 2. クライアントシークレットを生成する

OAuth を行うには `Client ID` と `Client Secret` が必要になります。`Client ID` は自動生成されますが、`Client Secret` は手動で生成しなければならないため、`Generate a new client secret` をクリックします。 (認証が必要になると思います)


<a href="https://github.com/user-attachments/assets/f125da18-1110-4bc6-ad02-157dffc669b4" >
  <kbd>
    <img src="https://github.com/user-attachments/assets/f125da18-1110-4bc6-ad02-157dffc669b4" width="700" />
  </kbd>
</a>

<br />
<br />


生成に成功した場合、次のように表示されます。

<a href="https://github.com/user-attachments/assets/4dd24a65-4658-4f81-bbc0-3c919c1a036e" >
  <kbd>
    <img src="https://github.com/user-attachments/assets/4dd24a65-4658-4f81-bbc0-3c919c1a036e" width="700" />
  </kbd>
</a>

<br />
<br />

### 3. Client ID と Client Secret をプロジェクトに保存する

プロジェクト内の `.envファイル` (無ければ新しく作成してください) に、先程までの手順で生成した `Client ID` と `Client Secret` をコピペして保存してください。

```
# .env
GITHUB_KEY = '0v23********'
GITHUB_SECRET = '23d8********'
```