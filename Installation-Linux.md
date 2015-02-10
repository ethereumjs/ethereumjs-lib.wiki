# Install node.js

[From Here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager#debian-and-ubuntu-based-linux-distributions)
```
curl -sL https://deb.nodesource.com/setup | sudo bash -
sudo apt-get install -y nodejs
```


# Install ethereumjs-lib

```
git clone https://github.com/ethereum/ethereumjs-lib
cd ethereumjs-lib
git checkout develop
npm install .
```

# Running randomized tests

```
./bin/tester -r 'a State test you want to run'
```