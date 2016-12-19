When running jitcode on [HTCondor](https://research.cs.wisc.edu/htcondor/), some environment variables need to be set:

```python
import os
import tempfile

os.environ['PYTHON_EGG_CACHE'] = tempfile.mkdtemp()
os.environ['CC'] = 'gcc -w'
os.environ['PATH'] = '/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin'
```