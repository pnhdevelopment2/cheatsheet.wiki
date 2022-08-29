## Good looking table

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>

  body{ 
    margin: 2rem; 
    font-family: 'Calibri';
  }

  table{
    text-align: left;
    border-collapse: collapse;
    font-size: 0.8rem;
    line-height: 1.6;
  }

  tr:first-child {
    border-bottom: 3px solid;
    font-size: 1rem;
  }

  tr {
    border-bottom: 1px solid;
  }

  td{
      padding-right: 3rem;
  }

  </style>
  <title>Document</title>
</head>
<body>

<h1 style="font-size: 1.5rem; margin-bottom: 0.1rem;">An Example of A Table</h1>
<table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
    <tr>
    <td>Some Scam</td>
    <td>Mr Gilespe</td>
    <td>Australia</td>
  </tr>
</table>
<p style="font-size: 0.6rem;"><i>Source:</i> Commonwealth Government of Australia, 2019</p>

</body>
</html>

```