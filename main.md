開発ゴール：型安全な「GitHub Repository Inspector」
GitHub APIを使用して、特定のユーザーのリポジトリ一覧を取得し、そのスター数や最終更新日を解析するSDK（およびそれを使ったツール）を作成してください。

必須要件（Technical Checklist）
Schema-First Validation:

APIからのレスポンスを信じず、Zod（または Valibot）を使ってパースしてください。パースに失敗したらその時点で型安全なエラーを投げるようにします。

Generic Request Methods:

get<T>(path: string): Promise<T> のような、エンドポイントごとに型を指定できる汎用メソッドをベースに構築してください。

Advanced Types の活用:

APIのパス（例：/users/{username}/repos）をテンプレートリテラル型で定義し、パスパラメータを型安全に埋め込める仕組みに挑戦してみてください。

Error Handling with Discriminated Unions:

throw を使わず、戻り値を { success: true, data: T } | { success: false, error: string } のような「判別可能な共用体」で返す関数を作成してください。

開発のステップ例
Step 1: GitHubのPersonal Access Tokenを取得し、まずは axios か fetch でリポジトリ情報を叩く。

Step 2: 取得したJSONを Zod でスキーマ定義し、型を抽出（z.infer<typeof schema>）する。

Step 3: 自分のSDKクラスを作り、getUserRepos('octocat') と呼んだ時に、返り値のプロパティ（stargazers_count 等）が完璧に補完されるようにする。

これが完成すると…
「外部APIの仕様変更で、実行時に突然アプリが落ちた」という事故を未然に防ぐ、防御的なコードが書けるようになります。

まずは、どのライブラリ（axios か、標準の fetch か、など）を使って進めたいか決まっていますか？決まっていれば、それに基づいた Zod との組み合わせコードの雛形を提案します。