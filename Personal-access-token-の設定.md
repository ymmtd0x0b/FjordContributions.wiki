FjordContributions では GitHub に関する情報を GitHub API ( Octokit ) を使用して取得しています。

GitHub API を扱うには Access Token が必要になるため(※1)、以下の手順を参考に `Personal access token` を生成しプロジェクトに保存してください。


## 手順

### 1. Personal access token を生成する

[Fine-grained personal access tokens](https://github.com/settings/tokens?type=beta) にアクセスし、以下の項目を埋めて `Generate token` をクリックする。 

- Token name

  基本的には何でも良いですが、リンクさせるプロジェクト名と同じ名前にすると削除する際の目印となって便利だと思います。

- Expiration

  トークンの有効期限です。こちらも何日でも良いですが、期限切れになった際は再生成＆プロジェクトへ保存が必要になります。

入力例

<a href="https://github.com/user-attachments/assets/39eb2724-9cf2-4952-b1b2-244182e3cacc" >
  <kbd>
    <img src="https://github.com/user-attachments/assets/39eb2724-9cf2-4952-b1b2-244182e3cacc" width="700" />
  </kbd>
</a>

<br />
<br />

生成に成功した場合、次のように表示されます。

<a href="https://github.com/user-attachments/assets/56441b3e-9a5b-438c-86ce-5c49909e04a0" >
  <kbd>
    <img src="https://github.com/user-attachments/assets/56441b3e-9a5b-438c-86ce-5c49909e04a0" width="700" />
  </kbd>
</a>

<br />
<br />


### 2. Personal access token をプロジェクトに保存する
プロジェクト内の `.envファイル` (無ければ新しく作成してください) に、先程の手順で生成した Personal access token をコピペして保存してください。

```
# .env
GITHUB_ACCESS_TOKEN = 'github_pat_11AW********'
```


<br />
<br />

<hr>

※1: 厳密には GitHub API を利用するだけならトークンは必須ではありませんが、その場合アクセス制限が掛かってしまうため FjordContributions ではトークンを必須としています。