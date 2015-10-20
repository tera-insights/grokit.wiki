If something has the property `matrix`, then it should:

* have a public field `Matrix` that is a type
* have a public field `Inner` that is a type contained inside the matrix
* have a public method `const Matrix& GetMatrix() const`.

If a state has the property `list`, then it should:

* have a public field `Vector` that is the list type.
* have a public field `Tuple` that is the type for each element.
* have a public method `const Vector& GetList() const`.