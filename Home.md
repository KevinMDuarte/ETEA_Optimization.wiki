The developed algorithm is an optimisation version of the exponential transient excision algorithm (ETEA) presented in https://arxiv.org/abs/1509.07234. The optimisation is done by using a linear algebra performance library (BLAS) and by using advantageous properties of the matrices. 

Following is a list of the properties of the matrices. The italic properties cannot or are not used to achieve a better performance.
- A : (nxn)       symmetric, 1-banded, _toeplitz_
- B : (nxn)       symmetric, 1-banded, _toeplitz_
- L : (nxn)      _diagonal_ (TODO: try using this property to speed up the computation)
- R : ((n-1)xn)   _"bidiagonal"_ (TODO: try using this property to speed up the computation)

- BtB :(nxn)      symmetric, 2-banded, _?toeplitz?_
- RA : ((n-1)xn)  _tri?-diagonal_ (TODO: try using this property to speed up the computation)
- P  : TODO
- Q : (nxn)       symmetric, 3?-banded, _?toeplitz?_