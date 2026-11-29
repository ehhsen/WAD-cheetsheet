huzaif, anas, kahsif and shahzaib will push here


WAD Cheat Sheet Week 10
Roll no : 3023,3026
1. SELECT    `getElementById('id')` | `querySelector('.c')` (first) | `querySelectorAll('.c')` (NodeList, has `forEach`)
             `getElementsByClassName()` = live HTMLCollection (no `forEach`)

2. CONTENT   `innerHTML` parses tags | `textContent` all raw text | `innerText` visible text (CSS aware)
             `input.value` is always a string

3. LISTEN    `el.addEventListener('click', fn, {once:true})` | `removeEventListener` needs same `fn` reference

4. FLOW      Capture (window → target), then target, then bubble (target → window)
             Default = bubble | 3rd argument `true` = capture

5. TARGET    `e.target` = element actually clicked | `e.currentTarget` = element holding listener

6. STOP      `e.stopPropagation()` halts flow | `stopImmediatePropagation()` also blocks same-element listeners
             `e.preventDefault()` cancels default action (form submit, link)

7. DELEGATE  `ul.addEventListener('click', e => { if (e.target.matches('li')) ... })`
             use `e.target.closest('li')` for nested children; works for items added later

8. DATASET   `<div data-user-id="5">` → `el.dataset.userId` (camelCase, string value)

9. CREATE    `document.createElement('li')` | `li.textContent = 'x'` | `ul.append(li)`
             `appendChild()` | `prepend()` | `remove()` | `setAttribute('id','a')`

10. CLASS     `el.classList.add / remove / toggle / contains / replace('old','new')`

11. CLOSURE  `function counter(){ let c=0; return () => ++c }`
             `const n=counter(); n(); n();` → 1, 2 (c stays private)

12. TRAP      `for (var i=0;i<3;i++) setTimeout(()=>console.log(i))` → 3,3,3
             with `let` → 0,1,2 (each loop gets its own i)

13. REGEX     `/pattern/` = special characters define a pattern
             `\d` = digit (0–9) | `\d{5,8}` = 5–8 digits
             `{n}` exact n | `{n,m}` range | `{n,}` n or more

14. QUANT.    `*` = 0+ | `+` = 1+ | `?` = 0 or 1 (optional)
             `A*B*` = 0+ A followed by 0+ B | `A+B+` = 1+ A followed by 1+ B
             `A?B?` = A & B optional (0 or 1 each)

15. CLASS     `[123abc]` = any ONE char from set | `[0-9]` digits | `[a-z]` lowercase
             `[A-Z]` uppercase | `[a-zA-Z0-9]` letters/digits | `[^0-9]` non-digit

16. DOT       `.` = any single character (except line breaks by default)
             `.b.d.` = any char + b + any char + d + any char
             `^` inside `[]` = NOT | outside `[]` = start of string

17. ANCHOR    `^` = start | `$` = end | `/^pattern$/` = whole string match
             `/^\d{5}$/` = exactly 5 digits

18. ESCAPE    `\` = escape special char | `\.` = literal dot | `\/` = literal slash
             Used to match special characters literally

19. EMAIL     `/^[^@]+@[^@]+(\.[a-zA-Z0-9]+)?$/`
             `[^@]+` = 1+ chars except @ | `@` literal | `\.` literal dot | `?` optional

20. GROUP     `(pattern)` = capture part of match | `$1 / $2 / $3` = captured groups in replace()
             `exec()` returns match + captured groups

21. DATE      `3/11/2026` → `/(\d{1,2})\/(\d{1,2})\/(\d{4})/`
             `$1` month | `$2` day | `$3` year

22. FLAGS     `/pattern/g` = all occurrences | `/pattern/` = first occurrence (match)
             `g` = global | `i` = case-insensitive

23. REGEX     `regex.test(str)` → true/false | `regex.exec(str)` → match + groups
             `test()` checks pattern | `exec()` returns match details

24. STRING    `str.match(regex)` | `replace(regex,new)` | `search(regex)`
             `match()` = matching text | `replace()` = replace matches
             `search()` = first match index | `split()` = array

25. SPLIT     `"a-b-c".split("-")` → `["a","b","c"]`

1. forEach()
forEach() is used to run a function for every element in an array.
Syntax
array.forEach((element, index) => {
});
Example
const numbers = [1, 2, 3, 4, 5];
numbers.forEach((number) => {
  console.log(number);
});
Output
text
1
2
3
4
5
With index
javascript
const fruits = ["Apple", "Banana", "Mango"];
fruits.forEach((fruit, index) => {
  console.log(index, fruit);
});
Important
- forEach() runs the function for each element.
- It does not return a new array.
- It is mainly used when you want to perform an action for every element.
2. find()
find() is used to find the first element that satisfies a condition.
Syntax
array.find((element) => {
  return condition;
});
Example
const numbers = [10, 20, 30, 40];
const result = numbers.find((number) => number > 25);
console.log(result);
Output
30
Only the first matching element is returned.
Example with objects
const users = [
  { name: "Ali", age: 20 },
  { name: "Ahmed", age: 25 },
  { name: "Sara", age: 22 }
];
const user = users.find((user) => user.age > 21);
console.log(user);
Important
- Returns the first matching element.
- If no element matches, it returns undefined.
3. map()
map() is used to create a new array by changing each element.
Syntax
const newArray = array.map((element) => {
  return newValue;
});
const numbers = [1, 2, 3, 4];
const doubled = numbers.map((number) => {
  return number * 2;
});
console.log(doubled);
Output
[2, 4, 6, 8]
Short version
const doubled = numbers.map(number => number * 2);
const users = [
  { name: "Ali", age: 20 },
  { name: "Ahmed", age: 25 }
];
const names = users.map(user => user.name);
console.log(names);
Output
["Ali", "Ahmed"]
Important
- map() returns a new array.
- The original array is not changed by map().
- Use map() when you want to transform every element.
4. reduce()
reduce() is used to reduce an array to a single value.
For example, it can be used to calculate a sum, total, average, etc.
Syntax
array.reduce((accumulator, currentValue) => {
  return accumulator + currentValue;
}, initialValue);
Example — Sum of numbers
const numbers = [10, 20, 30, 40];
const total = numbers.reduce((sum, number) => {
  return sum + number;
}, 0);
console.log(total);
Output
100
Short version
const total = numbers.reduce((sum, number) => sum + number, 0);
For:
[10, 20, 30, 40]
The calculation is approximately:
0 + 10 = 10
10 + 20 = 30
30 + 30 = 60
60 + 40 = 100
Important
- reduce() usually returns one final value.
- The first parameter is commonly called the accumulator.
- The second parameter is the current value.
- An initial value can be provided after the callback.
5. sort()
sort() is used to sort the elements of an array.
Example — Alphabetical sorting
const fruits = ["Mango", "Apple", "Banana"];
fruits.sort();
console.log(fruits);
Output
["Apple", "Banana", "Mango"]
Sorting Numbers
Be careful when sorting numbers.
Incorrect for normal numeric sorting
const numbers = [10, 5, 100, 20];
numbers.sort();
console.log(numbers);
JavaScript sorts values as strings by default.
Ascending order
numbers.sort((a, b) => a - b);
Result:
[5, 10, 20, 100]
Descending order
numbers.sort((a, b) => b - a);
Result:
[100, 20, 10, 5]
Important
sort() changes the original array.
6. Common Array Methods
Here are some other useful JavaScript array methods:
| Method | Purpose |
|---|---|
| forEach() | Performs an action for every element |
| map() | Creates a new array by transforming elements |
| find() | Finds the first matching element |
| filter() | Creates a new array containing matching elements |
| reduce() | Reduces an array to one value |
| sort() | Sorts the array |
| includes() | Checks whether a value exists |
| indexOf() | Finds the index of a value |
| push() | Adds an element to the end |
| pop() | Removes the last element |
| shift() | Removes the first element |
| unshift() | Adds an element to the beginning |
 Comparison
| Method | Returns | Main Use |
| forEach() | undefined | Do something for every element |
| find() | First matching element | Find one element |
| map() | New array | Transform elements |
| reduce() | Single value | Calculate or accumulate |
| sort() | Sorted array | Sort elements |


forEach → Do something to each item
find    → Find one item
map     → Change every item
reduce  → Combine items into one result
sort    → Arrange items
Mini Example Using Multiple Methods
const numbers = [1, 2, 3, 4, 5];
forEach
numbers.forEach(number => {
  console.log(number);
});

find
const found = numbers.find(number => number > 3);
console.log(found);
// map
const doubled = numbers.map(number => number * 2);
console.log(doubled);
reduce
const total = numbers.reduce((sum, number) => sum + number, 0);
console.log(total);
 sort
const values = [40, 10, 30, 20];
values.sort((a, b) => a - b);
console.log(values);
One-Line Revision
forEach() → execute for every element
find()    → get the first matching element
map()     → create a new transformed array
reduce()  → convert array into one value
sort()    → arrange elements in order
Key Difference
map()     → returns an array
find()    → returns one element
reduce()  → returns one final value
forEach() → performs an action and returns nothing useful
    
    
    


