- Create a directory as a Package called `ecommerce`
- create a file called `__init__.py` --> a directory that contain this file is considered as package
- after that create our module file inside the directory
```python
# shipping.py

def calc_shipping():
   print('calc_shipping')

```
- let import the module
```python
#app.py
import ecommerce.shipping
# or
from ecommerce import shipping as sp # use as to simplify the name
# or
from ecommerce.shipping from calc_shipping, second_method, third_method...

```




