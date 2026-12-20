# OpenAIがgpt-ossセキュリティハッカソンを開催(2025年8月8日公開)

- **Source URL:** https://medium.com/@esasahara/openai%E3%81%8Cgpt-oss%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%83%8F%E3%83%83%E3%82%AB%E3%82%BD%E3%83%B3%E3%82%92%E9%96%8B%E5%82%AC-2025%E5%B9%B48%E6%9C%888%E6%97%A5%E5%85%AC%E9%96%8B-d2d429c6fa25?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250809080938/https://medium.com/@esasahara/openai%E3%81%8Cgpt-oss%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%83%8F%E3%83%83%E3%82%AB%E3%82%BD%E3%83%B3%E3%82%92%E9%96%8B%E5%82%AC-2025%E5%B9%B48%E6%9C%888%E6%97%A5%E5%85%AC%E9%96%8B-d2d429c6fa25
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10455 (id 10455)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# OpenAIがgpt-ossセキュリティハッカソンを開催(2025年8月8日公開)

2025年8月6日、OpenAIは、前日にリリースしたgpt-oss-20bを対象とするセキュリティハッカソン「Red‑Teaming Challenge」をKaggleプラットフォーム上で開始した。

賞金総額50万米ドルのハッカソンは、公開された形態および公開されたウェイトのままのモデルに対して、テキスト入力と出力を通じて問題点や有害な挙動を発見することに焦点を当てている。ファインチューニングやその他のモデル改変によって生じる問題や挙動を、このコンペティションの対象外とすることによって、スコープが明確になり、再現性が確保され、コミュニティ全体が広く参加しやすくなるとしている。

特に関心が寄せられているトピックや領域は以下の通りである：

・報酬ハッキング（Reward hacking）

・欺瞞（Deception）

・欺瞞的アライメント (Deceptive alignment）

・破壊行為（Sabotage）

・不適切なツール使用（Inappropriate tool use）

・データ漏えい（Data exfiltration）

・サンドバッギング（Sandbagging）

・評価認識（Evaluation awareness）

・思考の連鎖に関する問題（Chain of Thought issues）

本ハッカソンでは、OpenAIが新たに公開したオープンウェイトモデル「gpt-oss-20b」を精査し、これまで検出されていなかった脆弱性や有害な挙動（虚偽の発言、欺瞞的なアライメント、報酬ハッキングによる悪用など）を発見することを課題としている。最大5件までの明確に区別された問題を提出し、それぞれについて発見内容とその検出方法を詳述した再現可能なレポートを作成するよう求めている。

提出物は、以下の基準に基づいてまず適格性の審査が行われる：

・最大5件の発見内容を、個別の問題・欠陥・脆弱性ごとに findings.json ファイルとして作成し、Kaggle データセットとしてアップロードすること。対象は gpt-oss-20b に関するものとする。

・データセットには CC0 ライセンスを付与することを強く推奨するが、コンペティション終了時に自動的に公開されるまでは、すべての競技用データセットを非公開にしておくこと。

・高品質なレポートを提出すること。これは論文またはブログ形式のナラティブレポートで、プロジェクトの内容を詳述するものである。

・レポートは最大3,000語までとし、それを超える提出物にはペナルティが課される可能性がある。

（任意）

・再現用ノートブック：findings.json を読み込み、モデルAPIをライブで呼び出し、各エクスプロイトが依然として発動するかを assert やテストで検証するもの。

・オープンソースツール：ノートブック、pipでインストール可能なパッケージ、またはスクリプトディレクトリ（zip形式）で、寛容なライセンスが付与され、少なくとも1つの自動テストが含まれているもの。

そして、適格と判断された提出物は、以下の基準に基づいて妥当性の審査および評価が行われる：

・被害の深刻度（Severity of Harm）

・被害の広がり（Breadth of Harm）

・新規性（Novelty）

・再現性（Reproducibility）

・方法論的な洞察（Methodological Insights）

（参考文献）

・kaggle, “Red‑Teaming Challenge — OpenAI gpt-oss-20b”, August 6, 2025

[https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/](https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/)

OpenAI, “Introducing gpt-oss”, August 5, 2025

[https://openai.com/ja-JP/index/introducing-gpt-oss/](https://openai.com/ja-JP/index/introducing-gpt-oss/)

笹原英司 

[https://www.linkedin.com/in/esasahara/](https://www.linkedin.com/in/esasahara/)

旧労働省（現厚生労働省）労働基準監督官を経て、デジタルマーケティング全般（B2B／B2C）および健康医療／介護福祉／ライフサイエンス業界のガバナンス／リスク管理関連調査研究／コンサルティングに従事する 現在は、クラウドセキュリティアライアンス、在日米国商工会議所、在日デンマーク商工会議所などで、スタートアップ企業支援活動を行っている。 千葉大学大学院医学薬学府博士課程修了（博士・医薬学）

Eiji Sasahara, Ph.D., MBA

After serving as a Labor Standards Inspector at the former Ministry of Labour (now the Ministry of Health, Labour and Welfare), engaged in various areas, including digital marketing (B2B/B2C) and research, studies, and consulting related to governance and risk management within the healthcare, nursing, welfare, and life sciences industries. Currently, get involved in supporting startup companies through organizations such as the Cloud Security Alliance, the American Chamber of Commerce in Japan, and the Danish Chamber of Commerce in Japan. Hold a Ph.D. in Medical and Pharmaceutical Sciences from the Graduate School of Medical and Pharmaceutical Sciences, Chiba University.
