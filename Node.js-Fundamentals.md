Core Modules  
"assert"- the basis for most Node Unit Testing is built-in assert module.  
-----------------------------------------------------------------------------------------------------------   
1.It basically tests a condition and if the condition fails, throws an error.   
2.It is analogous to JUnit in Java and "equal" is the assert module's most used assertion.  
3.//assert.equal("expected value","actual value","assertion message");  
4.assertions such as notEqual, strictEqual, notStrictEqual are also used while testing common cases.  
5.In addition to compare Objects, assert module offers deepEqual, notDeepEqual, which performs the equality test on object properties and if the property itself is an object, it recursively tests the equality.  
/* Using "ok" to test a asynchronous function -below code shows how to test asynchronous functions

   function toDoAsyncTest(callback){
    toDoAsync(function(value){
        assert.equal(1000,value,"1000 should be the value");
        callback();
    })
}
toDoAsyncTest(function(){
    console.log("test was passed");
})



