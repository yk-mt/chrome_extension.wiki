# # Manifest V3
## [Content Security Policy（CSP）](https://developer.chrome.com/docs/apps/contentSecurityPolicy/)について 
### 制限されること（上記ページより引用）
* Chrome アプリ ページではインライン スクリプトを使用できません。この制限により、<script>ブロックとイベント ハンドラー ( <button onclick="...">) の両方が禁止されます。
* アプリ ファイル内で外部リソースを参照することはできません (ビデオ リソースとオーディオ リソースを除く)。外部リソースを iframe に埋め込むことはできません。
* eval()やnew Function()などの文字列から JavaScript へのメソッドは使用できません
