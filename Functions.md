Functions are the meat of any code. It is what makes everything simple and easy to understand. A function can simply be defined as such.

    Given some input(s), the function will then do an operation and return an output.

I put something into a box and the box does something and then I open the box and get my output.

input -> box -> output


Let us start off with a simple idea of mathematical equations that you should be familiar with. You know the x^2 function takes some x and will multiply it by itself to get the y output. You normally see it in this notation.

    f(x) = x^2

Now this we could turn into a function

    int squaredvalue(int x)

Let us just look at the fuction call. This is just the inputs and output of a function. We can call this the black box. As in we are using a level of abstraction to simplify this. We put in some number and it does something(squares the number) and returns an output.

Now if we call squaredvalue on 6 we get 36 or in code form

    squaredvalue(6) -> returns 36

    int squaredvalue(int x){
        return x*x;
    }