# Takeaway
### Style your console.log by adding `%c`

`console.log('%c I am beck', 'font-size: 54px; color: red');`

### testing > only show when failed

`const p = document.querySelector("p")`

`console.assert(p.classList.contains("ouch"), 'you r wrong')`

### cleaning

`console.clear()`

### viewing DOM element

`console.dir(p);`

// group console.log

`console.group("we are the champion")`
// group console.log

console.group("we are the champion")
//console.groupCollapsed("we are the champion")
console.log("JoJo");
console.log("Mona Lisa");
console.groupEnd("we are the champion")

`console.log("JoJo");`

`console.log("Mona Lisa");`

`console.groupEnd("we are the champion")`

### count
console.count("Beck");
console.count("Beck");
console.count("Bian");
console.count("Beck");
console.count("Bian");

### timing
`console.time("fetching data");`
`fetch('https://jsonplaceholder.typicode.com/todos/1')`
  `.then(response => response.json())`
  `.then(json => {`
    `console.timeEnd("fetching data");`
		`console.log(json)}`
`);`