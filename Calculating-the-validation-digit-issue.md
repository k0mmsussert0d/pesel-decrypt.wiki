# Assumptions
Let's say our PESEL number is _abcdefghjik_, where {a,b,...,k} are integers. The _k_ integer is a validation digit, the result of calculation using _a, b, ... , k_.

# Algorithm
To calculate _k_ integer, we initiate:

`z = 9*a + 7*b + 3*c + 1*d + 9*e + 7*f + 3*g + 1*h + 9*i + 7*j`

We take every digit of the PESEL string starting from the first one, multiply by _y_ (_y = 9_ one the first loop), add it to the _z_ sum and decrease _y_ by _2_. If _y = 5_, we repeat the decreasing. If _y < 0_, we set it _9_ again.

Let's call the result of this operation _z_.
Now, what we do is:

`k = z % 10`

and we've got the final result. _k_ is always one-digit result.

# What went wrong?
To make this clear, let's use an example. Let's assume there is a woman, born on 1910-12-01 (YYYY-MM-DD). Her PESEL may be _1012010652k_. _k_ is validation digit. First two digits of PESEL are last digits of year. She was born in 20th century, so we don't add _20_ to month value, it remains _12_. Day is _01_. She is female, so she gets even integer, _2_ for instance. Let's calculate validation digit for her PESEL.

`9*1 + 7*0 + 3*1 + 1*2 + 9*0 + 7*1 + 3*0 + 1*6 + 9*5 + 7*2 = 86`
`86 % 10 = 6`

But, in the era before modern, ubiquitous computers, officials had to do a lot of paperwork. One may swap YY and DD values and make the number looks like _0112100652k_. Let's calculate k for it:

`9*0 + 7*1 + 3*1 + 1*2 + 9*1 + 7*0 + 3*0 + 1*6 + 9*5 + 7*2 = 86`
`86 % 10 = 6`

Despite of no difference between validation digits, this mistake could've been easily noticed and fixed. However, incorrect PESEL numbers exist. Not only such with incorrect date format. There are numbers with incorrect gender indicator, incorrect validation digit or repeated ordinal. All these mistakes were revealed, while migrating database to the new computer system. Even though, they have never got corrected, because of their amount and call of tough paperwork.

# Conclusion
## Simply. We **CANNOT** assume whether given PESEL number exist or not based on its validity.