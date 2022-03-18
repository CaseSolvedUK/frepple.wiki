Is the planning engine actually a pre-built binary?

https://github.com/CaseSolvedUK/frepple/blob/c169ff08593b7776d7f0d7315a764cb71db346ef/freppledb/execute/management/commands/runplan.py#L272

Apparently frepple is a built python module that can be used independently:

https://frepple.org/docs/current/integration-guide/low-level-integration/python.php

Is the released community edition python module crippled?

Yes, there is no [forecast object](https://github.com/frePPLe/frepple/tree/master/src/model) for example

## How to use the frepple python module:
1. Compile frepple according to this:
[Install Guide](https://frepple.org/docs/current/installation-guide/linux-compiling.php)

2. Copy and setup the shared object:
```
cp ../bin/libfrepple.so /usr/lib/
nano ~/.bashrc
  alias python='python3'
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib
  ldconfig
```

3. Log out and back in

4. Put the missing pythonextension.cpp file in frepple/src:

```
#include "frepple.h"
#include "freppleinterface.h"
using namespace frepple;

/** Used to initialize frePPLe as a Python extension module. */
PyMODINIT_FUNC PyInit_frepple(void)
{
  try
  {
    // Initialize frePPLe, without reading the configuration
    // files init.xml or init.py
    FreppleInitialize(false);
    return PythonInterpreter::getModule();
  }
  catch(const exception& e)
  {
    PyErr_SetString(PyExc_SystemError, e.what());
    return nullptr;
  }
  catch (...)
  {
    PyErr_SetString(PyExc_SystemError, "Initialization failed");
    return nullptr;
  }
}
```

5. Install the frepple library extension. Take the version from frepple/build/setup.py
```
cd frepple/src
export LIB_DIR=/usr/lib
export VERSION=6.21.0
python -m pip install setuptools wheel
python setup.py build
python -m pip install .
```
[For more build info](https://docs.python.org/3.7/extending/building.html)

[For more frepple API info](https://frepple.org/docs/current/integration-guide/low-level-integration/python.php)

[Frepple Domain Model](https://frepple.org/docs/current/model-reference/domain-model.php)