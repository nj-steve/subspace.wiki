subspace 安装

Subspace-Node - This is the executable that actually makes the connection with the Subspace Network

Subspace-Farmer - This is the executable that will actually farm for rewards on your allocated storage plots.

File Descriptor Limit: Linux has a hard limit of 100k file descriptors. Exceeding this may cause errors. Substrate has a default limit of 10k. Check and adjust the limit at /proc/sys/fs/file-max. Refer to this tutorial for changing the limit.

Dependencies: If you encounter an error related to libgomp.so.1, install the libgomp1 library with sudo apt-get install libgomp1.

chmod +x subspace-farmer-ubuntu-x86_64-skylake-gemini-3h-2024-mar-29

chmod +x subspace-node-ubuntu-x86_64-skylake-gemini-3h-2024-mar-29

### 官方示例：
<pre>
# Replace `INSERT_YOUR_ID` with a nickname you choose
# Copy all of the lines below, they are all part of the same command
  ./subspace-node-ubuntu-x86_64-skylake-gemini-3h-2024-mar-29 \
    run \
    --chain gemini-3h \
    --base-path NODE_DATA_PATH \
    --farmer \
    --name "INSERT_YOUR_ID"
</pre>

### 脚本示例
startnode.sh	
<pre>
#!/bin/bash
# Replace `INSERT_YOUR_ID` with a nickname you choose
# Copy all of the lines below, they are all part of the same command

setsid ./subspace-node run \
  --chain gemini-3h \
  --base-path "/lotus_data/subspace_node" \
  --blocks-pruning 256 \
  --state-pruning archive-canonical \
  --name "sh195" \
  --out-peers 1000 \
  --in-peers 1000 \
  --rpc-methods unsafe \
  --rpc-cors all \
  --rpc-listen-on 0.0.0.0:9945 >> node.log 2>&1 &
</pre>

### Start Advanced CLI Farmer
<pre>
# Replace `PATH_TO_FARM` with location where you want you store plot files
# Replace `WALLET_ADDRESS` below with your account address from Polkadot.js wallet
# Replace `PLOT_SIZE` with plot size in gigabytes or terabytes, for example 100G or 2T (but leave at least 60G of disk space for node and some for OS)
./subspace-farmer-ubuntu-x86_64-skylake-gemini-3h-2024-mar-29 farm --reward-address WALLET_ADDRESS path=PATH_TO_FARM,size=PLOT_SIZE	
</pre>
	
### start_farmer.sh
<pre>
#!/bin/bash
 # Replace `PATH_TO_FARM` with location where you want you store plot files
 # Replace `WALLET_ADDRESS` below with your account address from Polkadot.js wallet
 # Replace `PLOT_SIZE` with plot size in gigabytes or terabytes, for example 100G or 2T (but leave at least 60G of disk space for node and some for OS)

setsid ./subspace-farmer \
 farm --reward-address   st6m7RZ1MVxX6abMBdLS4XGTjeRmbEX3Qn22spHjZu62VTSBh \
 path=/lotus_data/plot0,size=2100G  \
 path=/lotus_data/plot1,size=2100G  \
 path=/lotus_data/plot2,size=2100G  \
 path=/lotus_data/plot3,size=2100G  \
 path=/lotus_data/plot4,size=2100G  \
 path=/lotus_data/plot5,size=2100G  \
 path=/lotus_data/plot6,size=2100G  \
 path=/lotus_data/plot7,size=2100G  \
 path=/lotus_data/plot8,size=2100G  \
 path=/lotus_data/plot9,size=2100G  \
 path=/lotus_data/plot10,size=2100G  \
 --out-connections 500 \
 --pending-out-connections 500 \
 --sector-downloading-concurrency 2 \
 --sector-encoding-concurrency 2 \
 --farm-during-initial-plotting=true \
 --node-rpc-url ws://172.20.19.5:9945 >> farmer.log 2>&1 &
</pre>	
<pre>
./subspace-node run --chain gemini-3h --farmer --base-path /lotus_data/subspace_node --blocks-pruning 256 --state-pruning archive-canonical --name sh195 --out-peers 1000 --in-peers 1000 --rpc-methods unsafe --rpc-cors all --rpc-listen-on 0.0.0.0:9945	
</pre>

./subspace-farmer farm --reward-address st6m7RZ1MVxX6abMBdLS4XGTjeRmbEX3Qn22spHjZu62VTSBh path=/lotus_data/plot0,size=2100G path=/lotus_data/plot1,size=2100G path=/lotus_data/plot2,size=2100G path=/lotus_data/plot3,size=2100G path=/lotus_data/plot4,size=2100G path=/lotus_data/plot5,size=2100G path=/lotus_data/plot6,size=2100G path=/lotus_data/plot7,size=2100G path=/lotus_data/plot8,size=2100G path=/lotus_data/plot9,size=2100G path=/lotus_data/plot10,size=2100G --out-connections 500 --pending-out-connections 500 --sector-downloading-concurrency 2 --sector-encoding-concurrency 2 --farm-during-initial-plotting=true --node-rpc-url ws://172.20.19.5:9945

<pre>
./subspace-farmer farm --reward-address st6m7RZ1MVxX6abMBdLS4XGTjeRmbEX3Qn22spHjZu62VTSBh <br/>
path=/lotus_data/plot0,size=2100G <br/> 
path=/lotus_data/plot1,size=2100G <br/>
path=/lotus_data/plot2,size=2100G <br/>
path=/lotus_data/plot3,size=2100G <br/>
path=/lotus_data/plot4,size=2100G <br/>
path=/lotus_data/plot5,size=2100G <br/>
path=/lotus_data/plot6,size=2100G <br/>
path=/lotus_data/plot7,size=2100G <br/>
path=/lotus_data/plot8,size=2100G <br/>
path=/lotus_data/plot9,size=2100G <br/>
path=/lotus_data/plot10,size=2100G <br/>
--out-connections 500 <br/>
--pending-out-connections 500 <br/>
--sector-downloading-concurrency 2 <br/>
--sector-encoding-concurrency 2 <br/>
--farm-during-initial-plotting=true <br/>
--node-rpc-url ws://172.20.19.5:9945
</pre>



