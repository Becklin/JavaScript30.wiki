# Takeaway
* `Array.from(array-like or iterable)` return new array from string, set, map, arguments, 
* `var el = document.querySelector(".myclass");` return the **first** element of myClass
* `sort` `arr.sort([compareFunction])`
> `function compare(a, b) {
  if (在某排序標準下 a 小於 b) {
    return -1;
  }
  if (在某排序標準下 a 大於 b) {
    return 1;
  }
  // a 必須等於 b
  return 0;
}`

> `function compareNumbers(a, b) {
  return a - b;
}`
* `find` is like `filter`, but instead returns just the one you're looking for.
* `findIndex`