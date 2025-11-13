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
[詳細](https://tcd-theme.com/2021/04/javascript-difference-let-const.html)

</details>

`JavaScript`のグローバルオブジェクトに定義されている記述の省略が可能な`window`オブジェクトのメンバーに`document`オブジェクトがあるため`const document =`と宣言する必要がない

<details>
<summary>オブジェクト(object)とは</summary>

「object」という英単語を日本語訳すると「物」、「物体」、「目的」、「対象となる物」などと出てくるが、プログラミング用語としての「object」は最後の「対象となる物」が一番近しいと考える

</details>

`document.getElementById` は、`HTML` 要素の `ID` を指定して要素を取得するメソッド

<details>
<summary>具体例</summary>

```JavaScript
const excelDataInput = document.getElementById('excel-data-input');
```
```HTML
<textarea id="excel-data-input" rows="10" style="width: 100%;" placeholder="Excelからコピーしたデータをここに貼り付けてください..."></textarea>
```
HTMLで指定した`id="excel-data-input"`を`JavaScript`で取得するために`document`(対象となる物)、それが何かというと`getElementById`というメゾットで引数(id)を指定しそれを`const excelDataInput`で`excelDataInput`オブジェクトとするという意味