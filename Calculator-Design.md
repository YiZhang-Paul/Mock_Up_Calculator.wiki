Though calculators supported in this application vary in terms of behaviors and functionalities in some aspects, their core design idea and the data flow is largely similar:

> input data -> expression builder -> expression parser (into a parse tree) -> evaluate result

To better illustrate the process, we will take the example of a series of input ["5", "+", "6", "log"];

1. input data will be fed into an [expression builder](ExpressionBuilder) which builds up a valid math expression, e.g. above input stream will be transformed into expression: "5 + 6 log";
2. the expression builder will proceed to [parenthesize](Parenthesizer) the expression which can be parsed into a parse tree, e.g. the above expression "5 + 6 log" will be parenthesized into "( 5 + ( 6 log ) )";
3. the parenthesized expression will be passed into a [parser](ExpressionParser), which will parse the expression into a [parse tree][Parse Tree], illustrated below:

<p align="center">
  <img width="25%" height="25%" src="https://user-images.githubusercontent.com/23227930/40648325-2d41b056-62fc-11e8-9cf5-76164e944e30.png" alt="parse tree" />
</p>

4. finally, the [evaluator](Evaluator) will traverse the parse tree recursively and calculate result of the expression. 

[Parse Tree]: http://interactivepython.org/runestone/static/pythonds/Trees/ParseTree.html "Parse Tree"