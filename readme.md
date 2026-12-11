# leetcode

## Easy
### 1. (2619). Array Prototype Last
```js
Array.prototype.last = function() {
    if(this.length>0){
        return this[this.length-1]
    }else{
        return -1
    }
    
};
```
### 2. (2665). Counter II

```js
var createCounter = function(init) {
    const reset = init
    return{
        increment : ()=>{
            init++
            return init 
        },
        reset : ()=>{
            init = reset
            return reset
        },
        decrement: ()=>{
            init--
            return init
        }
    }
};
```
## Medium
###