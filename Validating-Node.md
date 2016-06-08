### Deploy a validating node on Windows Server
1. System Requirements
  + CPU: 2 Core
  + Memory: 4G
  + Network Bandwidth: 5M
  + Operating System: Windows Server 2012 or above
1. Runtime Environment
  + [.NET Framework 4.6.1 Runtime](https://www.microsoft.com/zh-cn/download/details.aspx?id=49981)
  + [Visual C++ Redistributable](https://www.microsoft.com/zh-cn/download/details.aspx?id=48145)
1. How to install
  + Compile Miner Project，or just download Miner program package from our website
  + Copy Miner program package to target server
  + Open ports in the firewall：10332,10333,20332,20333
  + Run Miner.exe Start service  
    `Miner.exe` start a validating node
    `Miner.exe /rpc` start an validating node with RPC server

### Deploy a validating node on RedHat/CentOS
1. System Requirements
  + CPU: 2 Core
  + Memory: 4G
  + Network Bandwidth: 5M
  + Operating System: Red Hat Enterprise Linux 7.1 or above，CentOS 7.1 or above
1. Runtime Environment
  + libicu  
    `yum install libicu`
  + libunwind  
    `wget http://download.savannah.nongnu.org/releases/libunwind/libunwind-1.1.tar.gz`  
    `tar -xvf libunwind-1.1.tar.gz`  
    `./configure`  
    `make`  
    `make install`  
    `echo "/usr/local/lib" > /etc/ld.so.conf.d/usr_local_lib.conf`  
    `/sbin/ldconfig`
  + sqlite  
    `yum install sqlite-devel`
  + .Net Core  
    `wget https://raw.githubusercontent.com/dotnet/cli/rel/1.0.0-preview1/scripts/obtain/dotnet-install.sh`  
    `bash dotnet-install.sh --version 1.0.0-preview1-002702 --install-dir ~/dotnet`  
    `ln -s ~/dotnet/dotnet /usr/local/bin`
1. How to install
  + Compile Miner Project，or just download Miner Miner program package from our website
  + Copy Miner program package to target server
  + Open ports in the firewall：10332,10333,20332,20333
  + Run Miner.dll Start service  
    `dotnet Miner.dll` start a validating node
    `dotnet Miner.dll /rpc` start a validating node with RPC server

###How to use
1. Console Command  
   `version` show the version of current program
   `clear` clear screen  
   `exit` exit program
1. Check node information  
   `show node` show the addresses and ports of other nodes which being connected to you
   `show state` show the state of current synchronizing blockchain which 
1. Wallet Operation 
   `create wallet <path>` Create wallet  
   `open wallet <path>` Open wallet  
   `list account` List all accounts in your wallet  
   `list address` List all contract address in your wallet