First Header | Second Header
--- | ---
Cell 1 | Cell 2
Column one | Column two

***

<table>
  <tr>
    <th rowspan="2"></th>
    <th colspan="2"> Scalar </th>
    <th colspan="2"> Array </th>
  </tr>
  <tr>
    <th> Native </th>
    <th> Object </th>
    <th> Native </th>
    <th> Object </th>
  </tr>
  <tr>
    <td> <b>Input</b> </td>
    <td> bool <br> short <br> ushort <br> int <br> long <br> double <br> string <br> DateTime <br> Decimal </td>
    <td> bool <br> double <br> string <br> ExcelError <br> ExcelMissing <br> ExcelEmpty <br> ???ExcelReference??? <br> object[,] </td>
    <td> double[] </td>
    <td> bool <br> double <br> string <br> ExcelError <br> ExcelMissing<sup>1</sup> <br> ExcelEmpty <br> ???ExcelReference??? </td>
  </tr>
  <tr>
    <td> <b>Output</b> </td>
    <td> bool <br> short <br> ushort <br> int <br> long <br> double <br> string <br> DateTime <br> Decimal </td>
    <td> bool <br> short <br> ushort <br> int <br> uint <br> long <br> ulong <br> double <br> string <br> DateTime <br> Decimal <br> ExcelError <br> ExcelMissing <br> ExcelEmpty <br> ExcelReference </td>
    <td> double[] </td>
    <td> double[] <br> string[] <br> ExcelMissing[] <br> ExcelEmpty[] <br> ExcelReference[] <br> object[,] </td>
  </tr>
</table>
<sup>1</sup> object[1,1] <== ExcelMissing