Always start a component name with a capital letter.

```function Welcome(){
  return <div>Hello World </div>
}```

* Props must be read-only.
* Do not modify state directly — use a function.
* Free up resources taken by resource when they are destroyed.
* More about lifecycle — https://reactjs.org/docs/state-and-lifecycle.html
* Avoid using console.log(). Console.log effects performance.

Event handling 
Bind in the constructor to avoid performance problems of re-rendering

```/*Good practice*/
constructor(){
  super()
  this.handleClick = this.handleClick.bind(this)
}

/*Bad practice */
handleClick = () =>{
//do something
}
Or
<button onClick ={this.handleClick().bind(this)} />```

Conditional Rendering
Try to eliminate conditional render inside render function, handle conditional render in a separate component.

```/*Bad */
function Greeting(props) {
  const isLoggedIn = props.isLoggedIn;
  if (isLoggedIn) {
    return <UserGreeting />;
  }
  return <GuestGreeting />;
}
/*Good */
render(){
  <Greeting isLoggedIn={false} />
}```

### List and key
Key is a required string attribute when creating lists of elements
Elements generated inside a map() call need key
Keys within arrays should be unique among their siblings
https://reactjs.org/docs/lists-and-keys.html



### Performance improvement

forEach
Map()
forEach() function does not return any value. It simply discards.
 map() utilizes return values and actually returns a new array of the same size.
forEach() is 70% slower than map()
It’s faster than forEach()
forEach() may be preferable when you’re not trying to change the data in your array, but instead, want to just do something with it — like saving it to a database or logging it.
map() might be preferable when changing or altering data. Not only is it faster but it returns a new Array. This means we can do cool things like chaining on other methods ( map(), filter(), reduce(), etc.)


Filter vs Reduce

Filter() : filter executes the callback and check its return value. If the value is true element remains in the resulting array but if the return value is false the element will be removed for the resulting array and return a new array.
When to use it :
Use filter() when you want only matching values.
	Ex: you have an array of posts and you want posts from a specify users.

Reduce(): reduce method of the array object is used to reduce the array to one single value.
Ex : var sample = [1, 2, 3]
	var sum = sample.reduce((sum, elem) => sum + elem)

reduce takes a callback. Inside this callback, we get two arguments sum & elem. The sum is the last returned value of the reduce function. For example, initially, the sum value will be 0 then when the callback runs on the first element it will add the elem to the sum and return that value. On the second iteration, the sum value will be first elem + 0, on the third iteration it will be 0 + first elem + second elem.

So that is how reduce works it reduces the array into one single value and returns it upon completion.

When to use it: 
Use reduce() when you want to perform an operation on all the value and in return you want a single value.
Ex: you want total no of like on all the post you have.

Pure component  VS functional component 

Pure component is one of the most significant ways to optimize React applications. The usage of Pure Component gives a considerable increase in performance because it reduces the number of render operation in the application.


This is because PureComponent changes the life-cycle method shouldComponentUpdate and adds some logic to automatically check whether a re-render is required for the component. This allows a PureComponent to call the method render only if it detects changes in state or props.

A functional component is a function which returns just a react component. It does not have, its own state(also known as StateLess Component).

When to use it : 
Suppose you want to create a label with some beautiful UI which will be used to rate the credibility of a profile like BEGINNER, MODERATE, EXPERT. Since its a very small component whose re-render will hardly make any difference and creating a new component for such a small case will be time-consuming. 
