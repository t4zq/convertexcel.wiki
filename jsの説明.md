 ### HTML要素の取得
```javascript
const excelDataInput = document.getElementById('excel-data-input');
const generateBtn = document.getElementById('generate-btn');
const generateCsvBtn = document.getElementById('generate-csv-btn');
const outputSection = document.getElementById('output-section');
const csvOutputSection = document.getElementById('csv-output-section');
const latexOutput = document.getElementById('latex-output');
const csvOutput = document.getElementById('csv-output');
const downloadCsvBtn = document.getElementById('download-csv-btn');
const significantFiguresSelect = document.getElementById('significant-figures');
```
`const`は一度値を代入すると再代入できない変数を宣言するためのキーワード<br>
`let`は値の再代入ができる一方で、constはできない<br>
<details>
<summary>具体例</summary>

approved
```javascript
let a = 1; // 変数宣言 
a = 10; // 再代入 
```
not approved
```javascript
const b = 1; // 変数宣言 
const b = 10; // 再宣言 
```
[補足] `const`で宣言された変数は再代入できないが、それが配列やオブジェクトの場合、その中身（要素やプロパティ）を変更することは可能
[詳細](https://tcd-theme.com/2021/04/javascript-difference-let-const.html)

</details>

`JavaScript`には、ブラウザ環境における最上位の階層に`window`オブジェクト（グローバルオブジェクト）が存在する</br>
`document`オブジェクトは、この`window`オブジェクトのメンバー（プロパティ）として最初から定義されているため、開発者が`const document = ...`のように宣言する必要はない（window.は記述を省略可能である）

<details>
<summary>オブジェクト(object)とは</summary>

「object」という英単語を日本語訳すると「物」、「物体」、「目的」、「対象となる物」などと出てくるが、プログラミング用語としての「object」は最後の「対象となる物」が一番近しいと考える（補足：一般的には、関連するデータ（プロパティ）と機能（メソッド）をまとめた集合体を指す`object``propaty.method(""）`)

</details>

`getElementById`は、引数で指定した`ID`を持つ`HTML`要素を、`document`（HTML文書全体）から検索して取得するメソッド

<details>
<summary>具体例</summary>

```JavaScript
const excelDataInput = document.getElementById('excel-data-input');
```
```HTML
<textarea id="excel-data-input" rows="10" style="width: 100%;" placeholder="Excelからコピーしたデータをここに貼り付けてください..."></textarea>
```
これは、`HTML`で指定された`id="excel-data-input"`を持つ要素を、`JavaScript`で操作対象として取得するコードである</br>
`document`（`HTML`文書）に対して`getElementById`というメソッドを呼び出し、引数に`'excel-data-input'`を渡している  
そして、取得した要素（この場合は`<textarea>`）を、`const excelDataInput`という名前の定数に代入（格納）している

</details>

```JavaScript
/**
 * @param {string} inputData - 貼り付けられたテキストデータ
 * @returns {Array<Array<string>>} 解析されたデータ配列
 */
```
`@param`と`@returns`はそれぞれ`function`の入力と出力を表している  
$`y=f(x)`$ で考えるとわかりやすいのでは  
`string`は`document`がオブジェクトに対してプリミティブで文字列を表す  
簡単に言うと、`document`は「ウェブページそのものを操作するための道具」であり、`string`は「文字というデータそのもの」
```JavaScript
function parseExcelData(inputData) {
```
```JavaScript
try {
    // 改行で分割
    const lines = inputData.split('\n');
    const data = [];
    let maxCols = 0;
```
```JavaScript
for (let i = 0; i < lines.length; i++) {
```
