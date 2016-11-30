
The idea of recursion is to call itself. If you have ever seen the movie Inception, you can think of it as entering a dream within a dream just like the film except this time it is dealing with functions.

Let us take a look at a recursive function.

int foo(int x){
    return 1 + foo(x);
}


This function foo takes in an integer x and will return 1 + foo(x). So let us see what happens when we input 3.

foo(3) -> return 1 + foo(3) -> return 1 + foo(3) -> return 1 + foo(3)->...

Now you might be wondering when the function will stop calling itself. Well, in this case it never will. It will continuously run forever. This is why all recursive functions need a way to end itself. The common way of doing this is a base case. A base case is a condition usually at the start of the function(front end recursion). It can also come at the end (this is called tail end recursion).

So let us take a look at some front end recursion.

int foo(int x){
    if( x < 0 ){
        return 10;
    }
    return 1 + foo(x);
}

Now here is a recursive function with a base case. Let us see what happens when we run this.

foo(3) -> 3 > 0 -> return 1 + foo(3) -> 3 > 0 -> return 1 + foo(3) -> 3 > 0 -> return 1 + foo(3)->...

Well it looks like something has gone wrong. The function as it is written will never execute the base case if the input variable is >= 0. Let us try again.


int foo(int x){
    if( x < 0 ){
        return 10;
    }
    return 1 + foo(x-1);
}

Here we go. This might work now.

foo(3) -> return 1 + foo(2) -> return 1 + foo(1) -> return 1 + foo(0)-> return 1 + foo(-1) -> -1 < 0 -> return 4 + 10

the function will return 14. It will go through four calls of foo and then will return 10 in the last call.