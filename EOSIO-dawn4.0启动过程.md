### 1.获取代码

```
git clone https://github.com/EOSIO/eos --recursive
git submodule update --init --recursive
```

### 2.编译代码

```
cd eos
./eosio_build.sh
```

其中遇到错误

```
/home/scott/eos/libraries/testing/test.cpp:4:10: fatal error:'eosio.token/eosio.token.wast.hpp' file not found
#include <eosio.token/eosio.token.wast.hpp>
^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1 error generated.
make[2]: *** [libraries/testing/CMakeFiles/chain_tester.dir/test.cpp.o] Error 1
make[1]: *** [libraries/testing/CMakeFiles/chain_tester.dir/all] Error 2
make: *** [all] Error 2
```
```
cd build/contracts 
make
```
合约编译成功之后，再重复执行 ./eosio_buil.sh

### 3.执行make install

```
cd build
sudo make install
```
### 4.dawn-4.0版本文件结构与之前有些差别，把tests文件夹拆分开，unittest单拿出一个文件，跑单元测试的时候：

```
cd  build/unittests
./unit_test
```
### 5.运行node 路径不变

详细请见：https://github.com/EOSIO/eos/wiki/Local-Environment#2-building-eosio
```
cd  build/programs/nodeos
./nodes 
```
eosio节点运行的block数据默认的位置：~/.local/share/eosio/nodeos/data/

eosio节点的钱包默认路径~/eosio-wallet
### 6.cleos 客户端增加了两个命令multising 和system

```
./cleos multisig -h
```
```
ERROR: RequiredError: Subcommand required
Multisig contract commands
Usage: ./cleos multisig SUBCOMMAND

Subcommands:
  propose                     Propose transaction
  review                      Review transaction
  approve                     Approve proposed transaction
  unapprove                   Unapprove proposed transaction
  cancel                      Cancel proposed transaction
  exec                        Execute proposed transaction
```
system 命令主要是把eosio.system合约的命令暴露出来，可以直接运行，但是在运行之前也是需要部署eosio.system合约的。
```
./cleos system  -h
```
```
ERROR: RequiredError: Subcommand required
Send eosio.system contract action to the blockchain.
Usage: ./cleos system SUBCOMMAND

Subcommands:
  newaccount                  Create an account, buy ram, stake for bandwidth for the account
  regproducer                 Register a new producer
  unregprod                   Unregister an existing producer
  voteproducer                Vote for a producer
  listproducers               List producers
  delegatebw                  Delegate bandwidth
  undelegatebw                Undelegate bandwidth
  buyram                      Buy RAM
  sellram                     Sell RAM
  claimrewards                Claim producer rewards
  regproxy                    Register an account as a proxy (for voting)
  unregproxy                  Unregister an account as a proxy (for voting)
  canceldelay                 Cancel a delayed transaction
```