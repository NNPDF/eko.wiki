To parse the rather abstract NLO expressions into a more numerical form we use the following tool chain

- Paper -> FORM: this is provided by the [authors](https://www.liverpool.ac.uk/~avogt/split.html)
- FORM -> Mathematica: provided by [FormGet](http://www.feynarts.de/formcalc/)
- simplify the expresisons in Mathematica using this [script](NLO.m) which also exports the expression to file via ``CForm``
- translate to Python using this [script](translate.py)
