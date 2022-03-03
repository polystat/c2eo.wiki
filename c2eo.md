operator|template|example|definition
:-:|:-:|:-:|:-:
add, sub, mul, div, mod|operator \<1\> \<2\>|add 5 7|\<1\> (+, -, *, /, %) \<2\>
add-int64, sub-int64|operator\<address1\> \<address2\>|add-int64 addr1 addr2|\<addr1\> (+, -) \<addr2\>
address|address \<ram\> \<position\> |adr1 ram1 0|decoration for accessing a specific position in `ram`
adrmemcpy|adrmemcpy <address> <ram> <size>|adrmemcpy adr1 ram1 5|copies the specified number of bytes from `ram` to `address`
as-bool|as-bool <1>|as-bool 4|converts number in TRUE or FALSE
as-bytes, as-double, as-string|operator <1>|as-bytes 2|converts argument to bytes
and, eq, geq, greater, less, leq, or, neq|operator \<1\> \<2\>|eq 4 7|\<1\> (&&, ==, >=, >, <, <=, \|\|, !=) \<2\> return 1 or 0 as result
get|get \<array\> \<index\>|get arr1 4|return the i element of array
if|if \<condition\> \<statement1\> \<statement2\>|if (eq 5 0) a b|as in the C
memadrcpy|memadrcpy \<ram\> \<address\> <size>|memadrcpy ram1 adr1 5|copies the specified number of bytes from `address` to `ram`
memcpy|memcpy \<ram1\> \<ram2\> \<size\>|memcpy ram1 ram2 8|copies the specified number of bytes from `ram1` to `ram2`
neg|neg \<1\>|neg 5|returns negative number
not|not \<1\>|not 4|!4
printf|printf \<format\> \<arg-list\>|printf "%d" 5|as in the C
ram|ram \<size\>|ram 1024|allocates the specified number of bytes
read-as-double|read-as-double \<address\>|read-as-double adr1|converts 8 bytes from address to double
read-as-int64|read-as-int64 \<address\>|read-as-int64 adr1|converts 8 bytes from address to int64
while|while \<condition\> \<statement\>|while (less 5 0) a|while cycle
write|write \<destination\> \<value\>|write adr1 5|write the value in destination like `memory`, `address`
---
```java
[args...] > global

  ram <size> > global-ram
  memory > empty-global-position
  ram <size> > return-ram
  memory > return-size
  address return-ram 0 > return

  // param-start - start posisition of local fun space in global-ram
  // param-size - sum number of bytes of all fun params
  [param-start param-size] > fun1

    // calculate start of local vars
    add param-start param-size > local-start

    // declaration fun params
    address global-ram (add param-start 0) > param_1
    address global-ram (add param-start <sizeof(param_1)>) > param_2
    ...
    address global-ram (add param-start <sizeof(param_(n-1))>) > param_n

    // declaration local vars
    address global-ram (add local-start 0) > local_var_1
    address global-ram (add local-start <sizeof(local_var_1)>) > local_var_2
    ...
    address global-ram (add local-start<sizeof(local_var_(n-1))>) > local_var_n

    seq > @
      // local variables initalization block
      write local_var_1 value
      ...

      // seq of commands
      ...

      // calling another fun
      // write fun params in global-ram
      write (address global-ram (add empty-global-position 0)) param_value_1
      write (address global-ram (add empty-global-position <sizeof(param_value_1)>)) param_value_2
      ...
      write (address global-ram (add empty-global-position <sizeof(param_value_(n-1))>)) param_value_n

      // fun call
      // fun2-call-size = fun2-param-size + fun2-local-size ?
      write empty-global-position (add empty-global-position <fun2-call-size>)
      fun2 (sub empty-global-position <fun2-call-size>) <fun2-param-size>
      write empty-global-position (sub empty-global-position <fun2-call-size>)

      // return statement
      write return-size <sizeof(value)>
      write return value

      TRUE
```