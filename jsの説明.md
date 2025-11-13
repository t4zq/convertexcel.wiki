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
`let`は値の再代入ができる一方で、constはできない。<br>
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

`JavaScript`のグローバルオブジェクトに定義されている記述の省略が可能な`window`オブジェクトのメンバーに`document`オブジェクトがあるため`const document = `と宣言する必要がない

<details>
<summary>オブジェクト(object)</summary>

「object」という英単語を日本語訳すると「物」、「物体」、「目的」、「対象となる物」などと出てくるが、プログラミング用語としての「object」は最後の「対象となる物」が一番近しいと考える。

<\details>