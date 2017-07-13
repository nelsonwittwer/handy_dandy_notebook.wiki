# Coercion 

What is the difference between `===` and `==` ?

`===` means during comparison, coercion is not allowed. So `42 === "42"` would be false. `==` compares with coercion. `42 == "42"` would be true.