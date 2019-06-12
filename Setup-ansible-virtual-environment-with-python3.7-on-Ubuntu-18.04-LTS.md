# Prerequisites

```
sudo apt install python3.7 python3.7-dev python3.7-venv python3-venv
```

# Set up virtual environment

```
cd ${your_project_directory}
python3.7 -m venv venv
source venv/bin/activate
pip installl --upgrade pip
pip install ansible
```

Example session.

```
$ mkdir ~/ansible-venv-experiment
$ cd ~/ansible-venv-experiment
$ python3.7 -m venv venv
$ source venv/bin/activate
(venv) $ pip install --upgrade pip
Cache entry deserialization failed, entry ignored
Collecting pip
  Using cached https://files.pythonhosted.org/packages/5c/e0/be401c003291b56efc55aeba6a80ab790d3d4cece2778288d65323009420/pip-19.1.1-py2.py3-none-any.whl
Installing collected packages: pip
  Found existing installation: pip 9.0.1
    Uninstalling pip-9.0.1:
      Successfully uninstalled pip-9.0.1
Successfully installed pip-19.1.1
(venv) $ pip install ansible
Collecting ansible
  Using cached https://files.pythonhosted.org/packages/fd/e2/94ecc42e0948c825d9e118cd84246ea57b850041fb9bf96ca24877062766/ansible-2.8.1.tar.gz
Collecting PyYAML (from ansible)
  Using cached https://files.pythonhosted.org/packages/a3/65/837fefac7475963d1eccf4aa684c23b95aa6c1d033a2c5965ccb11e22623/PyYAML-5.1.1.tar.gz
Collecting cryptography (from ansible)
  Using cached https://files.pythonhosted.org/packages/97/18/c6557f63a6abde34707196fb2cad1c6dc0dbff25a200d5044922496668a4/cryptography-2.7-cp34-abi3-manylinux1_x86_64.whl
Collecting jinja2 (from ansible)
  Using cached https://files.pythonhosted.org/packages/1d/e7/fd8b501e7a6dfe492a433deb7b9d833d39ca74916fa8bc63dd1a4947a671/Jinja2-2.10.1-py2.py3-none-any.whl
Collecting six>=1.4.1 (from cryptography->ansible)
  Using cached https://files.pythonhosted.org/packages/73/fb/00a976f728d0d1fecfe898238ce23f502a721c0ac0ecfedb80e0d88c64e9/six-1.12.0-py2.py3-none-any.whl
Collecting cffi!=1.11.3,>=1.8 (from cryptography->ansible)
  Using cached https://files.pythonhosted.org/packages/a0/ea/37fe21475c884f88a2ae496cab10e8f84f0cc11137be860af9eb37a3edb9/cffi-1.12.3-cp37-cp37m-manylinux1_x86_64.whl
Collecting asn1crypto>=0.21.0 (from cryptography->ansible)
  Using cached https://files.pythonhosted.org/packages/ea/cd/35485615f45f30a510576f1a56d1e0a7ad7bd8ab5ed7cdc600ef7cd06222/asn1crypto-0.24.0-py2.py3-none-any.whl
Collecting MarkupSafe>=0.23 (from jinja2->ansible)
  Using cached https://files.pythonhosted.org/packages/98/7b/ff284bd8c80654e471b769062a9b43cc5d03e7a615048d96f4619df8d420/MarkupSafe-1.1.1-cp37-cp37m-manylinux1_x86_64.whl
Collecting pycparser (from cffi!=1.11.3,>=1.8->cryptography->ansible)
  Using cached https://files.pythonhosted.org/packages/68/9e/49196946aee219aead1290e00d1e7fdeab8567783e83e1b9ab5585e6206a/pycparser-2.19.tar.gz
Installing collected packages: PyYAML, six, pycparser, cffi, asn1crypto, cryptography, MarkupSafe, jinja2, ansible
  Running setup.py install for PyYAML ... done
  Running setup.py install for pycparser ... done
  Running setup.py install for ansible ... done
Successfully installed MarkupSafe-1.1.1 PyYAML-5.1.1 ansible-2.8.1 asn1crypto-0.24.0 cffi-1.12.3 cryptography-2.7 jinja2-2.10.1 pycparser-2.19 six-1.12.0
```

```
(venv) $ ansible --version
ansible 2.8.1
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/home/hnakamur/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/hnakamur/ansible-venv-experiment/venv/lib/python3.7/site-packages/ansible
  executable location = /home/hnakamur/ansible-venv-experiment/venv/bin/ansible
  python version = 3.7.3 (default, Apr  3 2019, 19:16:38) [GCC 8.0.1 20180414 (experimental) [trunk revision 259383]]
```

# How to enter virtual environment

```
cd ${your_project_directory}
source venv/bin/activate
```

Example session

```
$ cd ~/ansible-venv-experiment
$ source venv/bin/activate
(venv) $
```

# How to exit from virtual environment

```
deactivate
```

Example session

```
(venv) $ deactivate
$
```
