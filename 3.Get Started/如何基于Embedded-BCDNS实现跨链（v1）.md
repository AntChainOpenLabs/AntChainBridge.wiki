# 1. 介绍🔎

本文档旨在介绍如何从零搭建一个本地可信跨链环境，其中涵盖AntChain Bridge Relayer（中继）、Embedded BCDNS（内置区块链域名服务）、PluginServer（插件服务）、四节点Committee PTC（委员会证明转换组件）以及两条Ethereum v2私有链的启动和注册流程。Embedded BCDNS是AntChain Bridge框架下定义并实现的区块链域名服务，它负责跨链身份认证、凭证签发与查询、区块链域名证书认证，以及跨链路由服务的注册和查询。Committee PTC负责验证跨链消息合法性，并由多个委员会节点对跨链消息完成背书。

![scan dingding](https://antchainbridge.oss-cn-shanghai.aliyuncs.com/antchainbridge/document/picture/wiki/play_guidelines/whole_stuff_with_ebcdns_v2.png?x-oss-process=image/resize,w_900/quality,Q_100)

上图大体介绍了整体操作的脉络。

- 操作者需要部署中继（Relayer）、运行在Relayer中的Embedded BCDNS服务、插件服务、四节点Committee PTC以及两条Ethereum v2私有链环境。本文以两条独立私链`eth01`和`eth02`互通为推荐示例，也说明了使用同一条私链注册两条逻辑链时需要注意的差异。
- 使用CLI工具生成BCDNS的密钥、自签根证书。
- 使用CLI工具生成Relayer公私钥，向BCDNS申请中继证书，会配置到Relayer中。
- 操作过程中，涉及很多证书，主要是中继证书，用于验证Relayer本身的权限和身份，然后是域名证书，区块链注册进中继之前，需要向BCDNS申请域名证书，目前可以通过中继申请，其余则是自签名的X.509证书，用于TLS连接。
- 私有链采用ethPandaOps的[工具](https://github.com/ethpandaops/ethereum-package)，部署完毕后会有很多预置的私钥。本文会给出推荐的以太坊v2客户端组合、fork约束和核验步骤。
- 整个操作，用到很多工具，比如Remix、MetaMask、Docker等，这里默认操作者熟悉相关操作。

## 1.1 本文要完成的目标

完成本文后，你应该得到一个可本地复现的四节点可信跨链环境：

- 两条Ethereum v2私链：`eth01`和`eth02`。
- 一个Relayer，它同时承载Embedded BCDNS能力。
- 一个PluginServer，加载`ethereum2`插件并为Relayer提供链访问能力。
- 四个Committee Node组成的Committee PTC，用于对链上共识状态和跨链消息进行验证与背书。
- 两条链分别完成域名证书、BBC系统合约、BTA（区块链信任锚）和TpBTA（第三方区块链信任锚）注册。
- 最后通过Demo合约从`eth.web3.01`向`eth.web3.02`发送一条无序跨链消息，并在接收链合约中读到结果。

本文是一份独立入门文档，所有关键步骤都会按实操顺序展开。排障经验会集中放在Q&A中，正文主流程只保留最终确认可行的做法。

## 1.2 整体架构

```mermaid
flowchart LR
    U["操作者 / CLI"] --> R["Relayer（中继）"]
    R --> B["Embedded BCDNS（内置域名服务）"]
    R --> P["PluginServer（插件服务）"]
    P --> E1["eth01：Ethereum v2 私链"]
    P --> E2["eth02：Ethereum v2 私链"]
    R --> C["Committee PTC（委员会证明转换组件）"]
    C --> N1["Committee Node 1"]
    C --> N2["Committee Node 2"]
    C --> N3["Committee Node 3"]
    C --> N4["Committee Node 4"]
    N1 --> P
    N2 --> P
    N3 --> P
    N4 --> P
```

可以把整条链路理解为三层：BCDNS负责“身份和域名可信”，PluginServer负责“访问异构链”，Committee PTC负责“验证并背书跨链可信状态”。Relayer把这三层串起来，完成链注册、锚定扫描和消息转发。

## 1.3 核心概念

- 域名证书：区块链加入跨链网络前，需要先向BCDNS申请域名证书。后续跨链身份、BTA和TpBTA都会依赖这个域名。
- BTA（Blockchain Trust Anchor，区块链信任锚）：描述某条链的可信起点、系统合约地址和链身份信息，是PTC验证该链状态的基础。
- TpBTA（Third Party Blockchain Trust Anchor，第三方区块链信任锚）：由Committee PTC对BTA进行验证和背书后生成，其他参与方可通过它确认这条链的可信状态。
- 背书根：Committee PTC中用于描述委员会节点、公钥和阈值策略的配置。本文采用四节点策略，至少3个节点背书通过。
- Anchor（锚定服务）：Relayer为每条已注册链启动的扫描与转发任务。它会持续读取链上状态和跨链消息，并推动后续验证、背书和投递。

## 1.4 推荐实操顺序

建议严格按下面顺序操作，避免把不可用的链状态提前写入Relayer：

1. 准备Docker、Kurtosis、JDK8、JDK21、MySQL、Redis和`grpcurl`。
2. 构建并启动Relayer，同时启用Embedded BCDNS。
3. 为Relayer申请并配置跨链证书。
4. 构建并启动PluginServer，安装`ethereum2`插件，并注册到Relayer。
5. 启动两条Ethereum v2私链，确认执行层区块、Beacon slot、light client update和finality（最终确定性）都正常。
6. 启动四个Committee Node，申请PTC证书，配置Embedded BCDNS客户端，注册并启动PTC service。
7. 为两条链申请域名证书，注册区块链，部署BBC系统合约。
8. 构造四节点背书配置，生成BTA，注册并上传TpBTA。
9. 启动两条链的Anchor（锚定服务），确认高度推进。
10. 部署Demo合约、配置授权、发送消息并查看接收结果。



# 2. 环境准备🔎

## 2.0 下载

- Docker

  可以参考[GetDocker](https://get.docker.com/)：

  ```
  wget -qO- https://get.docker.com/ | bash
  ```

- JDK

  这里需要分别下载JDK8和JDK21，建议使用[sdkman](https://sdkman.io/)进行下载和管理。

> [!IMPORTANT]  
> 除此之外，Ethereum v2插件和Committee PTC均使用Java21开发，组件PluginServer、Committee Node和Supervisor CLI需要使用JDK21运行，建议使用[sdkman](https://sdkman.io/)进行JDK下载和管理，或者自行下载JDK8和JDK21备用。

- 代码

  下载AntChain Bridge代码。

  ```
  git clone https://github.com/AntChainOpenLabs/AntChainBridge.git
  ```

### 目录规划和工具分工

建议把源码、安装包、运行态文件和临时输出分开保存。示例：

```text
/path/to/crosschain/
  AntChainBridge/                 # AntChain Bridge源码
  runtime/                        # 本地运行态：配置、证书、私链参数、日志等
  runtime/configs/                # BBC配置、Committee配置、BCDNS配置
  runtime/plugin-server/plugins/  # PluginServer插件目录
```

JDK版本建议固定如下：

| 场景 | 推荐版本 | 说明 |
| --- | --- | --- |
| Relayer、r-cli等传统命令 | JDK8 | 兼容性最好 |
| `ethereum2`插件、PluginServer、Committee Node、Supervisor CLI | JDK21 | 当前Ethereum v2和Committee PTC链路使用 |
| `EthBbcTools`、Demo链上状态读取工具 | JDK21 | 需要与`ethereum2`插件产物保持一致 |

以太坊环境相关工具建议优先参考官方或项目主页：

- [Kurtosis安装文档](https://docs.kurtosis.com/install/)
- [ethPandaOps ethereum-package](https://github.com/ethpandaops/ethereum-package)
- [Ethereum执行层JSON-RPC规范](https://ethereum.github.io/execution-apis/intro/)
- [Ethereum Beacon API规范](https://github.com/ethereum/beacon-APIs)
- [ChainSafe Lodestar文档](https://chainsafe.github.io/lodestar/)
- [MetaMask添加自定义网络](https://support.metamask.io/configure/networks/how-to-add-a-custom-network-rpc)

  

## 2.1 中间件

目前系统使用了MySQL和Redis，这里建议使用docker快速安装依赖。

### 2.1.1 安装并启动MySQL

首先通过脚本安装docker，或者在[官网](https://docs.docker.com/get-docker/)下载。

```plain
wget -qO- https://get.docker.com/ | bash
```

然后下载MySQL镜像并启动容器，注意这里指定了时区为`+08:00`，请修改为您的时区。

```plain
docker run -itd --name mysql-test -p 3306:3306 -e MYSQL_ROOT_PASSWORD='YOUR_PWD' mysql:8 --mysql-native-password=ON --default_time_zone +08:00
```

启动后建议先确认容器已运行，并能用后续配置中的账号连接。

### 2.1.2 安装并启动Redis

然后下载Redis镜像并启动容器：

```plain
docker run -itd --name redis-test -p 6379:6379 redis --requirepass 'YOUR_PWD' --maxmemory 500MB
```

### 2.1.3 初始化数据库

至少需要初始化三类表：

- Relayer主表：用于保存链注册、插件服务、消息池、锚定进度等数据。
- Committee Node表：用于保存委员会节点的系统配置、BTA、TpBTA、已验证共识状态等数据。
- Embedded BCDNS表：用于保存BCDNS根证书、域名证书、PTC trust root、TpBTA等数据。

Embedded BCDNS表容易被遗漏。启用内置BCDNS时，除了Relayer自身的DDL，还必须导入Embedded BCDNS JDBC DDL。缺少这部分表时，后续上传PTC trust root或查询TpBTA会失败。



## 2.2 启动内置了BCDNS功能的Relayer服务

### 2.2.1 生成Relayer账户并准备配置

- **启动Relayer**

首先，可以按照Relayer的[README](https://github.com/AntChainOpenLabs/AntChainBridge/blob/main/acb-relayer/README.md#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)的**快速开始**完成【编译】、【配置】、【跨链身份】，执行`generate-relayer-account `之后先不用申请Relayer跨链证书，先完成下面的配置工作。

在Relayer的安装目录，找到`config/application.yml`，将下面配置`relayer.network.node.crosschain_cert_path`注释掉，也就是先不配置Relayer跨链证书，不要忘记将`generate-relayer-account `的私钥文件路径填入配置`relayer.network.node.private_key_path`。

```
relayer:
  network:
    node:
      sig_algo: Ed25519
#      crosschain_cert_path: classpath:cc_certs/relayer.crt
      private_key_path: file: cc_certs/private_key.pem
```

之后按照【启动Embedded BCDNS】小节配置内置BCDNS功能，别忘记为BCDNS功能在relayer数据库中创建表，SQL脚本在[此](https://github.com/AntChainOpenLabs/AntChainBridge/blob/main/acb-sdk/bcdns-services/embedded-bcdns/embedded-bcdns-state-jdbc-spring-boot-starter/src/main/resources/ddl/mysql/ddl.sql)。

随后按照【运行】的步骤启动Relayer。

### 2.2.2 申请并配置Relayer跨链证书

- **准备Relayer证书CSR**

下面从内置的BCDNS完成Relayer跨链证书的申请，首先准备证书的证书签名请求（Certificate Signing Request, CSR）。

用法可以参考Relayer CLI文档，具体使用如下：

使用`generate-relayer-csr`生成CSR，指定`--pubkeyFile`到relayer account使用的公钥，即跨链身份小节中`generate-relayer-account`生成的公钥，拷贝生成的Base64字符串，在下一步中使用。

```
relayer:> generate-relayer-csr --pubkeyFile /path/to/public_key.pem
your CSR is 
AACXAAAAAA...KRMzgQAAAAAAA==
```

- **签署Relayer证书**

在当前版本中，Relayer无法申请自己的证书，需要通过向Embedded BCDNS获取。

这里需要使用[grpcurl](https://github.com/fullstorydev/grpcurl)或者[postman](https://www.postman.com)来发送grpc请求，这里给出`grpcurl`的示例。

将上一步中构建的CSR填入`certSigningRequest`请求中：

> [!NOTE]  
> -import-path 指定了存放embedded-bcdns-service.proto的文件夹路径，这里可以在这里[下载](https://github.com/AntChainOpenLabs/AntChainBridgePluginSDK/tree/main/bcdns-services/embedded-bcdns/embedded-bcdns-core/src/main/proto/embedded-bcdns-service.proto)proto文件，然后保存到本地。
>
> -d @ 指定了Embedded BCDNS的服务地址，默认是localhost:8090。

```
grpcurl -plaintext \
    -import-path /path/to/acb-sdk/bcdns-services/embedded-bcdns/embedded-bcdns-core/src/main/proto/ \
    -proto embedded-bcdns-service.proto \
    -d @ localhost:8090 \
    com.alipay.antchain.bridge.bcdns.embedded.grpc.EmbeddedBcdnsService/applyRelayerCertificate <<EOM
    {
                "certSigningRequest": "AACXAAAAAA...KRMzgQAAAAAAA=="
    }
EOM
```

运行之后，将返回类似下面的json数据，`applyReceipt`是用来查询证书签署结果的收据ID。

```json
{
  "applyRelayerCertificateResp": {
    "applyReceipt": "16b363c1...84c2cb91"
  }
}
```

运行下面命令，使用你的收据值替换`applyReceipt`参数，向Embedded BCDNS发送请求，查询证书。

```
grpcurl -plaintext \
    -import-path /path/to/acb-sdk/bcdns-services/embedded-bcdns/embedded-bcdns-core/src/main/proto/ \
    -proto embedded-bcdns-service.proto \
    -d @ localhost:8090 \
    com.alipay.antchain.bridge.bcdns.embedded.grpc.EmbeddedBcdnsService/queryRelayerCertificateApplicationResult <<EOM
    {
                "applyReceipt": "<替换为上一步返回的applyReceipt>"
    }
EOM
```

成功发送的话，可以拿到类似下面的返回，这里的Base64字段`certificate`是指Relayer README中提到的跨链证书。

```json
{
  "applicationResult": {
    "isFinalResult": true,
    "certificate": "AADzAQAAAAABAAAAMQEAQAAA...tAzoHKIeYVth+W6bjXjAQ=="
  }
}
```

可以使用CLI工具将Base64格式的证书转换成PEM格式，以用于Relayer。

```
relayer:> convert-cross-chain-cert-to-pem --base64Input AADzAQAAAAABAAAAMQEAQAAA...tAzoHKIeYVth+W6bjXjAQ==
-----BEGIN RELAYER CERTIFICATE-----
AAAIAgAAAAABAAAAMQEAKAAAAGRpZDpiaWQ6ZWY5OVJ6OFRpN3g0aTZ6eUNyUHlG
aXk5dXRzV0JKVVcCAAEAAAADAwA7AAAAAAA1AAAAAAABAAAAAQEAKAAAAGRpZDpi
...
4QlxLUp70uRK43ECAAcAAABFZDI1NTE5AwBAAAAAbA8zkKXCI4Iwp6KBERXOqKln
JT/qn36in7+iU6SsNEz0rsJpmEvVRT6adNVY7zS/ni35JwWf/zi60DKnQ7xaCA==
-----END RELAYER CERTIFICATE-----
```

参考Relayer README，在获得PEM格式的中继证书和密钥之后，将其配置到文件中，这里假设将证书和密钥分别放在`cc_certs/relayer.crt`和`cc_certs/private_key.pem`：

```
relayer:
  network:
    node:
      sig_algo: Ed25519
      crosschain_cert_path: file:cc_certs/relayer.crt
      private_key_path: file:cc_certs/private_key.pem
```

最后重启Relayer服务即可。

```
bin/stop.sh && bin/start.sh
```

### 2.2.3 启动验收

Relayer重启后，建议先确认三个端口和两个能力面都正常：

- Relayer网络端口：默认`8082`。
- Relayer管理端口：默认`8088`。
- Embedded BCDNS端口：默认`8090`。
- Relayer CLI可以连上管理端口并执行查询命令。
- `grpcurl`可以访问Embedded BCDNS服务。

只有Relayer和Embedded BCDNS都可用，后续的域名证书、Relayer证书、PTC证书和TpBTA上传才有可靠落点。



## 2.3 PluginServer

### 2.3.1 启动插件服务

- **启动插件服务**

  请按照插件服务的[README](https://github.com/AntChainOpenLabs/AntChainBridgePluginServer/blob/main/README.md)配置和启动插件服务（[v1.0.0](https://github.com/AntChainOpenLabs/AntChainBridgePluginServer/releases/tag/v1.0.0)），这中间需要用到中继的TLS证书，这往往在中继安装目录的`tls_certs/relayer.crt`。

### 2.3.2 构建并安装Ethereum v2插件

- **安装以太坊2.0插件**

  首先，进入路径`acb-sdk/pluginset/ethereum2/offchain-plugin`，执行下面命令，编译合约AB，这里要注意使用JDK21：

  ```
  mvn web3j:generate-sources
  ```

  然后，编译整个项目：

  ```
  mvn package -DskipTests 
  ```

  可以在项目`target`下面找到插件：`ethereum2-acb-plugin-1.0.0-plugin.jar`。

  或者从[release](https://github.com/AntChainOpenLabs/AntChainBridgePluginSDK/releases/tag/simple-ethereum-bbc-v0.1.1)下载，**重启插件服务可以重新加载插件**，或者使用[CLI](https://github.com/AntChainOpenLabs/AntChainBridgePluginServer/blob/main/ps-cli/README.md)工具。

  >  [!NOTE]  
  >
  > 注意编译ethereum2.0插件之前，需要先安装AntChain Bridge SDK。

  同一份`ethereum2-acb-plugin-1.0.0-plugin.jar`后续会被两个角色使用：PluginServer使用它访问Ethereum v2链并部署BBC系统合约，Committee Node使用它作为HCDVS（异构链数据验证服务）插件来验证Ethereum v2共识状态。因此，PluginServer和四个Committee Node中的插件版本要保持一致。

### 2.3.3 注册PluginServer到Relayer

- **注册PluginServer到Relayer**

  使用Relayer的CLI工具，注册PluginServer，这里用到插件服务的TLS证书`certs/server.crt`和URL，配置项按照本地环境填入即可，`pluginServerId`不要重复即可，后续注册区块链需要用到该ID。

  ```
  relayer:> register-plugin-server --address localhost:9090 --pluginServerId myps.id --pluginServerCAPath /path/to/certs/server.crt
  ```



## 2.4 以太坊v2私有链

本教程后续会注册`eth.web3.01`和`eth.web3.02`两条逻辑链。为了让从0开始搭建的环境更接近真实跨链流程，本文按两条独立的以太坊v2私链组织步骤，分别作为`eth01`和`eth02`。理论上也可以在同一条私链上注册两套不同的区块链配置和合约，但这会放大nonce、合约地址和账户复用问题，不建议作为新手入门路线。

以太坊v2环境是否可用，不能只看“链是否启动成功”。`ethereum2`插件还依赖Beacon light client相关接口，因此至少要同时满足下面四项：

- 执行层RPC（EL JSON-RPC）可以正常返回并持续增长区块号。
- Beacon API（共识层接口）可以正常返回并持续增长head slot。
- Beacon API返回的轻客户端更新（`light_client/updates`）是插件当前可消费的Deneb形态。
- 链已经进入finality（最终确定性），`finalized.epoch`不能长期停留在`0`。

```mermaid
flowchart TD
    A["启动 Ethereum v2 私链"] --> B["检查执行层 JSON-RPC 区块号"]
    B --> C{"区块号持续增长？"}
    C -- "否" --> X["先修执行层或Kurtosis环境"]
    C -- "是" --> D["检查 Beacon head slot"]
    D --> E{"slot 持续增长？"}
    E -- "否" --> Y["先修共识层或验证者"]
    E -- "是" --> F["检查 light_client/updates"]
    F --> G{"返回 Deneb 形态？"}
    G -- "否" --> Z["修正fork配置并重建私链"]
    G -- "是" --> H["检查 finality（最终确定性）"]
    H --> I{"finalized epoch 已推进？"}
    I -- "否" --> W["等待或修正客户端组合"]
    I -- "是" --> J["生成 eth2ChainConfig 并继续注册链"]
```

以太坊相关接口可以对照官方文档理解：执行层RPC参考[Ethereum执行层JSON-RPC规范](https://ethereum.github.io/execution-apis/intro/)，Beacon API参考[Ethereum Beacon API规范](https://github.com/ethereum/beacon-APIs)，Lodestar客户端参考[ChainSafe Lodestar文档](https://chainsafe.github.io/lodestar/)。本教程使用ethPandaOps的[ethereum-package](https://github.com/ethpandaops/ethereum-package)通过Kurtosis启动本地开发网，Kurtosis本身的安装可以参考[官方安装文档](https://docs.kurtosis.com/install/)。

### 启动私有链

ethPandaOps为社区提供了很多开发工具，本教程使用他们的[ethereum-package](https://github.com/ethpandaops/ethereum-package)。按照该项目README完成Kurtosis、Docker等依赖安装后，准备`network_params.yaml`。

在开始之前，先确认几个前提：

- Docker daemon已经启动，当前用户能执行`docker ps`。
- Kurtosis CLI已经安装，能执行`kurtosis version`。
- 本机可拉取Docker镜像。如果网络环境需要代理，应先为Docker和Kurtosis准备好代理配置。
- 规划好两条链的宿主机端口，避免和已有服务冲突。本文示例中`eth01`使用`32000/33000`端口段，`eth02`使用`32200/33200`端口段。
- 磁盘空间要预留充足。即使是本地开发网，执行层和共识层容器也会持续写入链数据、日志和镜像层。

Ethereum v2私链不是一个单进程服务，它至少包含三类角色：

- EL（Execution Layer，执行层）：负责EVM交易执行和JSON-RPC接口，本文使用`geth`。
- CL（Consensus Layer，共识层）：负责Beacon链、slot、finality和light client update，本文使用`lodestar`。
- VC（Validator Client，验证者客户端）：负责签名区块和attestation（证明），本文也使用`lodestar`。

这也是为什么不能只检查执行层RPC。执行层出块正常，但共识层不产生可用的light client update或finality不推进时，AntChain Bridge仍然不能把这条链当作可信源链使用。

> [!IMPORTANT]  
> 当前`ethereum2`插件依赖Beacon light client update，并且当前链路主要适配Deneb形态。建议显式使用`geth + lodestar v1.36.0`，并将私链固定为Deneb-only。不要只使用默认配置直接启动，否则可能出现链能出块、但插件无法消费light client update的情况。

推荐的客户端组合如下：

```yaml
participants:
  - el_type: geth
    cl_type: lodestar
    cl_image: chainsafe/lodestar:v1.36.0
    vc_type: lodestar
    vc_image: chainsafe/lodestar:v1.36.0
    count: 1
additional_services:
  - dora
```

不建议直接切回下面几类组合：

- `nimbus`：在Deneb-only minimal私链上可能出现无法正常产块，或无法提供可消费light client update的问题。
- `lighthouse + teku`：可能能返回Deneb形态update，但如果attestation/finality无法推进，后续仍然不能作为可信源链。
- `lodestar:stable`或`lodestar:unstable`：新版本可能不再支持为pre-Electra fork产块，不适合当前固定Deneb的验证链路。

推荐的fork约束如下：

```yaml
network_params:
  preset: minimal
  network: kurtosis
  seconds_per_slot: 6
  deneb_fork_epoch: 0
  electra_fork_epoch: 18446744073709551615
  fulu_fork_epoch: 18446744073709551615
```

这里的核心点是：

- `deneb_fork_epoch: 0`表示从genesis开始启用Deneb。
- `electra_fork_epoch`和`fulu_fork_epoch`设置为极大值，表示本地验证期间不要进入Electra/Fulu。
- 如果Beacon API返回`version = fulu`，当前教程中的`ethereum2`插件和HCDVS链路通常无法直接消费该形态，需要回到链配置修正fork参数并重建私链。

如果要启动两条独立私链，可以准备两份`network_params.yaml`，只修改`network_id`和宿主机端口映射。下面是一组端口示例，实际值可以按本机端口占用情况调整：

| 链 | network_id示例 | EL RPC示例 | Beacon API示例 |
| --- | --- | --- | --- |
| `eth01` | `2026042301` | `http://127.0.0.1:32003` | `http://127.0.0.1:33001` |
| `eth02` | `2026042302` | `http://127.0.0.1:32203` | `http://127.0.0.1:33201` |

`network_id`会影响链ID，也会影响MetaMask签名交易时使用的链标识。两条链必须使用不同`network_id`，否则MetaMask、交易签名和排查日志都会变得混乱。端口也必须分开，否则第二条链启动时可能因为端口占用失败，或者更糟糕的是你误把`eth02`配置连到了`eth01`的RPC。

建议为两条链分别保存配置文件：

```text
eth01-network_params.yaml
eth02-network_params.yaml
```

两个文件可以大体相同，只保留下面这些差异：

- `network_id`不同。
- EL RPC公开端口不同。
- Beacon API公开端口不同。
- Kurtosis enclave（运行环境）名称不同，例如`acb-eth01`和`acb-eth02`。

启动命令示例：

```bash
kurtosis run github.com/ethpandaops/ethereum-package --args-file ./eth01-network_params.yaml --enclave acb-eth01
kurtosis run github.com/ethpandaops/ethereum-package --args-file ./eth02-network_params.yaml --enclave acb-eth02
```

如果希望写成启动脚本，可以在脚本中显式设置Kurtosis路径、Docker socket和临时目录，示例：

```bash
export PATH="/path/to/kurtosis/bin:${PATH}"
export DOCKER_HOST="unix:///var/run/docker.sock"
export TMPDIR="/path/to/runtime/tmp"
```

启动后可以通过下面命令查看服务地址、端口、预置账户等信息：

```bash
kurtosis enclave inspect acb-eth01
kurtosis enclave inspect acb-eth02
```

`kurtosis enclave inspect`的输出很长，建议重点记录三类信息：

- 执行层RPC地址：后续写入BBC配置文件的`url`。
- Beacon API地址：后续写入BBC配置文件的`beaconApiUrl`，也用于生成`eth2ChainConfig`。
- 预置账户和私钥：后续可以选择其中不同账户分别用于Relayer部署BBC合约、Demo合约部署和手动测试交易。

如果启动时出现下面类似错误：

```text
permission denied while trying to connect to /var/run/docker.sock
```

这通常是宿主机Docker权限问题，不是链配置问题。请先确认当前用户有权限访问Docker socket，或者切换到具备Docker权限的用户后再启动。

成功启动以太坊私链之后，在Kurtosis输出内容中通常会包含预置账户和私钥，比如：

```text
......
"pre_funded_accounts": [
        {
            "address": "0x894354...aa776",
            "private_key": "bcdf2024...3bbe31"
        },
......
```

后续可以使用这些私钥完成BBC合约部署、跨链交易发送、Demo合约调用等操作。建议为`eth01`和`eth02`分别选择不同私钥，并且不要把同一个私钥同时用于注册链、部署业务合约和日常测试交易。

这里的账户分工建议如下：

- Relayer链账户：写入BBC配置文件中的`privateKey`，用于部署BBC系统合约和提交跨链交易。
- Demo部署账户：导入MetaMask，用于部署`SenderContract`和`ReceiverContract`。
- 临时测试账户：用于手动发交易或排查nonce问题。

如果所有操作都复用同一个私钥，最常见的问题是nonce冲突：Relayer后台交易、MetaMask手动交易和部署合约交易互相抢同一个账户的交易序号，最终表现为交易长时间pending、替换交易失败或合约部署地址不符合预期。

### 核验私链可用性

在继续注册区块链之前，先完成下面的核验。为了便于复制命令，可以先在终端中设置变量：

```bash
export ETH01_EL_RPC=http://127.0.0.1:32003
export ETH01_BEACON_API=http://127.0.0.1:33001
export ETH02_EL_RPC=http://127.0.0.1:32203
export ETH02_BEACON_API=http://127.0.0.1:33201
```

检查EL层区块号是否增长：

```bash
curl -fsS -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  "$ETH01_EL_RPC"

curl -fsS -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  "$ETH02_EL_RPC"
```

返回值中的`result`是十六进制区块号。间隔几秒重复执行，数值应该持续变大。如果执行层区块号不增长，先看Kurtosis容器状态和执行层日志，不要继续配置BBC。

检查Beacon head slot是否增长：

```bash
curl -fsS "$ETH01_BEACON_API/eth/v1/beacon/headers/head"
curl -fsS "$ETH02_BEACON_API/eth/v1/beacon/headers/head"
```

返回数据中的`data.header.message.slot`应该持续增长。slot增长说明共识层在推进，但这还不等于链已经可用于可信跨链，因为finality和light client update仍然可能不可用。

检查light client update形态是否为`deneb`：

```bash
curl -fsS "$ETH01_BEACON_API/eth/v1/beacon/light_client/updates?start_period=0&count=1"
curl -fsS "$ETH02_BEACON_API/eth/v1/beacon/light_client/updates?start_period=0&count=1"
```

如果刚启动时返回`No partialUpdate available for period 0`，先不要立即判断失败；只要区块、slot和finality都在推进，可以等待一段时间后再查。如果返回`version = fulu`，说明fork配置不符合本文路线，应回到`network_params.yaml`修正并重建私链。

检查finality是否推进：

```bash
curl -fsS "$ETH01_BEACON_API/eth/v1/beacon/states/head/finality_checkpoints"
curl -fsS "$ETH02_BEACON_API/eth/v1/beacon/states/head/finality_checkpoints"
```

重点看`finalized.epoch`。如果它长期停留在`0`，说明验证者证明或共识层finality没有正常推进。此时即使执行层区块号和Beacon slot都在增长，也不建议继续注册链。

只有当“EL block增长、Beacon slot增长、light client update为Deneb、finalized epoch推进”都成立时，才建议继续后面的BBC配置、BTA构造和TpBTA注册。否则后续步骤可能会把不可用的链状态注册进Relayer，排查成本会更高。

如果其中一项不成立，建议按下面顺序回退：

1. 执行层区块不增长：检查Docker、Kurtosis enclave和执行层容器日志。
2. Beacon slot不增长：检查共识层和验证者容器是否启动、是否能互联。
3. light client update不可用：等待一个同步周期后重查；若返回Fulu，重建Deneb-only链。
4. finality不推进：优先检查客户端组合、验证者职责和fork配置。

### 配置MetaMask

首先安装MetaMask，然后参考MetaMask官方的[添加自定义网络文档](https://support.metamask.io/configure/networks/how-to-add-a-custom-network-rpc/)分别添加`eth01`和`eth02`私链网络。RPC地址填写对应链的EL RPC地址，Chain ID填写对应`network_id`，Currency symbol可以填写`ETH`，区块浏览器URL本地环境可以先留空，再导入上一步从Kurtosis输出中获取的预置账户私钥。

> [!NOTE]  
> MetaMask主要用于后续Demo合约部署和手动发交易。注册区块链配置中使用的`privateKey`建议单独保留给Relayer使用，不要在MetaMask里频繁用于其他交易。

### 生成以太坊插件配置

注册区块链时，Relayer需要读取一份BBC配置文件。两条链需要分别准备配置，例如`eth01-bbc.json`和`eth02-bbc.json`。

关键字段说明如下：

| 字段 | 含义 |
| --- | --- |
| `bcdnsRootCertPem` | BCDNS根证书，可以在Embedded BCDNS的配置`acb.bcdns.embedded.root-cert-file`中找到 |
| `url` | 执行层EL JSON-RPC地址 |
| `beaconApiUrl` | Beacon API地址 |
| `privateKey` | Relayer在该链上部署BBC合约、提交跨链交易使用的EOA私钥 |
| `ethNetwork` | 本地私链填写`private-net` |
| `blockHeightPolicy` | 建议填写`FINALIZED`，让可信链路使用已finalize高度 |
| `eth2ChainConfig` | 通过`EthBbcTools getEth2Config`从Beacon API生成，不建议手工拼接 |
| `gasLimitPolicy` | 发送交易时如何填入gas limit，`ESTIMATE`表示发送前通过EL RPC估算 |
| `gasPricePolicy` | 发送交易时如何填入gas price，`FROM_API`表示通过服务API获取 |
| `gasPriceProviderSupplier` | gas price服务类型，`ethereum`表示通过EL RPC获取 |

配置模板如下，实际使用时请替换证书、RPC地址、私钥和`eth2ChainConfig`：

```json
{
    "bcdnsRootCertPem": "-----BEGIN BCDNS TRUST ROOT CERTIFICATE-----\nAAAVAgAAAA...npp1tvNQJKwumjAw=\n-----END BCDNS TRUST ROOT CERTIFICATE-----",
    "beaconApiUrl": "http://127.0.0.1:33001",
    "eth2ChainConfig": {},
    "ethNetwork": "private-net",
    "blockHeightPolicy": "FINALIZED",
    "gasLimitPolicy": "ESTIMATE",
    "gasPricePolicy": "FROM_API",
    "gasPriceProviderSupplier": "ethereum",
    "privateKey": "5f5510cf48668a08e3...1d5d47b163",
    "url": "http://127.0.0.1:32003"
}
```

下面介绍如何生成`eth2ChainConfig`。使用Java21执行插件自带工具，注意替换插件jar包路径和Beacon API地址：

```bash
java -cp /path/to/plugin-server/plugins/ethereum2-acb-plugin-1.0.0-plugin.jar \
  com.alipay.antchain.bridge.plugins.ethereum2.tools.EthBbcTools \
  getEth2Config http://127.0.0.1:33001 private-net
```

`eth02`同理：

```bash
java -cp /path/to/plugin-server/plugins/ethereum2-acb-plugin-1.0.0-plugin.jar \
  com.alipay.antchain.bridge.plugins.ethereum2.tools.EthBbcTools \
  getEth2Config http://127.0.0.1:33201 private-net
```

可以获得一段json作为返回，将其完整拷贝到BBC配置文件的`eth2ChainConfig`字段中，数据类似：

```json
{
  "forks": [
    {
      "epoch": 0,
      "name": "GENESIS",
      "version": "EAAAOA=="
    },
    {
      "epoch": 0,
      "name": "ALTAIR",
      "version": "IAAAOA=="
    },
    {
      "epoch": 0,
      "name": "BELLATRIX",
      "version": "MAAAOA=="
    },
    {
      "epoch": 0,
      "name": "CAPELLA",
      "version": "QAAAOA=="
    },
    {
      "epoch": 0,
      "name": "DENEB",
      "version": "UAAAOA=="
    }
  ],
  "genesis_time": 1735124997,
  "genesis_validators_root": "1h6khP66z65SmNUqK1gfPjBaUfMRKpJBuWjczwGfexE=",
  "network_name": "private-net",
  "remote_spec_config": {
    "SLOTS_PER_EPOCH": "32",
    "BLS_WITHDRAWAL_PREFIX": "0x00"
  }
}
```

> [!IMPORTANT]  
> 每次重建私链之后，都要重新生成`eth2ChainConfig`。因为`genesis_time`、`genesis_validators_root`、fork版本和远端spec都可能变化，继续使用旧配置会导致后续锚定、验证或背书失败。

这里的“重建私链”包括删除Kurtosis enclave后重新启动、修改`network_params.yaml`中的fork参数、修改`network_id`、更换客户端组合、清理容器数据目录后重新跑包等情况。单纯更换宿主机端口通常不会改变链的genesis，但如果你是通过重新创建enclave完成端口调整，也应按重建私链处理。判断原则很简单：只要Beacon API里的`genesis_time`或`genesis_validators_root`变了，BBC配置里的`eth2ChainConfig`就必须重新生成。

如果Beacon实现返回的`/eth/v1/config/spec`字段不完整，可能会影响`Eth2ChainConfig`构造。遇到这类问题时，应优先确认当前插件版本是否支持你的Beacon实现；但也要注意，插件兼容性只能解决“可兼容链的spec读取不完整”问题，不能替代链本身的fork和finality配置修正。

## 2.5 委员会（Committee）PTC

本文采用四节点Committee PTC作为唯一推荐路线。四节点模式更接近真实可信背书流程，可以验证“多数节点背书通过”的能力；为了让主流程保持清晰，本节不再展开其他部署模式。

在AntChain Bridge项目中，找到`acb-committeeptc`下面的README，按照“快速开始”部分执行【编译】、【安装】、【启动服务】三部分。实际部署时需要准备四套Committee Node运行目录、TLS配置、节点私钥和端口，常见规划如下：

| 节点 | gRPC端口示例 | 管理端口示例 | 说明 |
| --- | --- | --- | --- |
| `node1` | `10080` | `10088` | 默认节点 |
| `node2` | `10180` | `10188` | 第二个委员会节点 |
| `node3` | `10280` | `10288` | 第三个委员会节点 |
| `node4` | `10380` | `10388` | 第四个委员会节点 |

四个节点都需要安装同一版本的HCDVS插件，也就是前面构建出的`ethereum2-acb-plugin-1.0.0-plugin.jar`。如果插件版本不一致，后续背书结果可能不一致，排查成本会非常高。

### 2.5.1 申请PTC证书

在启动服务时，README用到了星火链网BCDNS，但是本教程使用了Embedded BCDNS，操作类似，这里给出过程：

紧接着“**第三步**”通过BCDNS申请PTC证书这里，需要拿着`generate-ptc-csr`之后的Base64结果，去向Embedded BCDNS申请PTC证书。这里使用默认的`X509_PUBLIC_KEY_INFO`（X.509公钥信息）身份类型，不要使用`BID`路线。

```
grpcurl -plaintext \
    -import-path /path/to/acb-sdk/bcdns-services/embedded-bcdns/embedded-bcdns-core/src/main/proto/ \
    -proto embedded-bcdns-service.proto \
    -d @ localhost:8090 \
    com.alipay.antchain.bridge.bcdns.embedded.grpc.EmbeddedBcdnsService/applyPTCCertificate <<EOM
    {
                "certSigningRequest": "AACXAAAAAA...KRMzgQAAAAAAA=="
    }
EOM
```

类似Relayer证书申请过程，BCDNS会返回收据信息，比如：

```
{
  "applyPTCCertificateResp": {
    "applyReceipt": "d6c4cfb9...8ba62995"
  }
}
```

然后查询PTC证书：

```
grpcurl -plaintext \
    -import-path /path/to/acb-sdk/bcdns-services/embedded-bcdns/embedded-bcdns-core/src/main/proto/ \
    -proto embedded-bcdns-service.proto \
    -d @ localhost:8090 \
    com.alipay.antchain.bridge.bcdns.embedded.grpc.EmbeddedBcdnsService/queryPTCCertificateApplicationResult <<EOM
    {
                "applyReceipt": "<替换为上一步返回的applyReceipt>"
    }
EOM
```

可以得到类似下面结果：

```
{
  "applicationResult": {
    "isFinalResult": true,
    "certificate": "AAAiAgAAAAABAAAA...kPXjFCuwkcb2/89m0QA"
  }
}
```

拷贝certificate的Base64内容，通过下面方式转换为PEM格式，并保存到特定文件，比如ptc.crt：

```
supervisor:> convert-cross-chain-cert-to-pem --base64Input AAAiAgAAAAABAAAA...kPXjFCuwkcb2/89m0QA
-----BEGIN RELAYER CERTIFICATE-----
AAAIAgAAAAABAAAAMQEAKAAAAGRpZDpiaWQ6ZWY5OVJ6OFRpN3g0aTZ6eUNyUHlG
aXk5dXRzV0JKVVcCAAEAAAADAwA7AAAAAAA1AAAAAAABAAAAAQEAKAAAAGRpZDpi
...
4QlxLUp70uRK43ECAAcAAABFZDI1NTE5AwBAAAAAbA8zkKXCI4Iwp6KBERXOqKln
JT/qn36in7+iU6SsNEz0rsJpmEvVRT6adNVY7zS/ni35JwWf/zi60DKnQ7xaCA==
-----END RELAYER CERTIFICATE-----
```

把上面的PEM格式PTC跨链证书保存到文件，打开Supervisor CLI配置文件./conf/config.json，找到ptc_certificate字段，把PTC证书文件的路径填到这个字段，要求重启Supervisor CLI。

### 2.5.2 启动Embedded BCDNS客户端

**第四步**，准备Embedded BCDNS的客户端配置文件。

填写下面Embedded BCDNS客户端的配置，server_address为BCDNS服务的地址：

```
{
    "server_address": "grpc://0.0.0.0:8090"
}
```

准备完毕后，保存到文件，比如bcdns.json备用。

在Supervisor CLI运行，启动EMBEDDED BCDNS客户端。

```
start-bcdns-client --bcdnsType EMBEDDED --bcdnsClientConfigPath ./bcdns.json
```

后续步骤按照README执行即可。

在“**第七步**，安装HCDVS插件”时，使用之前编译的`ethereum2-acb-plugin-1.0.0-plugin.jar`。

### 2.5.3 注册Committee PTC到Relayer

完成Committee Node的启动之后，需要将Committee PTC注册到Relayer

准备Committee PTC客户端的配置文件，比如`committee-client.json`，共两个参数tls_client_pem_pkcs8_key和tls_client_pem_cert，是用来和Committee Node建立链接用的，tls_client_pem_pkcs8_key为私钥，使用Relayer的tls_certs/relayer.key，类似地，tls_client_pem_cert使用Relayer的tls_certs/relayer.crt：

```
{
  "tls_client_pem_pkcs8_key": "-----BEGIN PRIVATE KEY-----\nMIIEvg...bFMRGr\n-----END PRIVATE KEY-----\n",
  "tls_client_pem_cert": "-----BEGIN CERTIFICATE-----\nMIIDmzCCA...KRgefoZTOpgk\n-----END CERTIFICATE-----\n"
}
```

启动r-cli，执行命令，ptcCertFile指向PTC的跨链证书，比如上面提到的ptc.crt，注意修改configFile和ptcCertFile的路径：

```
register-ptc-service --ptcServiceId myptc --configFile /path/to/committee-client.json --ptcCertFile /path/to/ptc.crt
```

注册完成后，建议继续启动PTC service，并确认服务状态为可用。后续构造BTA、注册TpBTA和验证Anchor状态都依赖这个PTC service。

### 2.5.4 四节点启动验收

进入区块链注册之前，四节点Committee PTC至少要满足下面几项：

- 四个Committee Node进程都在运行，gRPC端口和管理端口都可访问。
- 四个节点都安装了同一份`ethereum2` HCDVS插件。
- Supervisor CLI已经配置PTC证书，并能连接Embedded BCDNS。
- Relayer中已经注册并启动Committee PTC service。
- 后续`get-ptc-trust-root`能够返回`node1`到`node4`四个节点的网络信息和验证锚信息。



# 3. 注册区块链🔎

## 3.0 注册前检查清单

注册链之前先确认下面事项全部完成：

- Relayer和Embedded BCDNS已经启动，证书配置已经生效。
- PluginServer已经启动并注册到Relayer，`pluginServerId`后续可用。
- 四个Committee Node已经启动，Committee PTC service已经注册并可用。
- `eth01`和`eth02`两条Ethereum v2私链都已经通过执行层区块、Beacon slot、Deneb light client update和finality检查。
- 两条链的BBC配置文件已经分别准备好，且`eth2ChainConfig`来自各自的Beacon API。
- 准备好Relayer跨链身份的私钥和公钥，用于申请域名证书和签名BTA。

### 域名申请

区块链想要加入AntChainBridge跨链网络，需要向BCDNS申请域名和域名证书

- **注册BCDNS服务**

首先要构造Embedded BCDNS客户端的配置文件，这里给出模版，保存到本地，假设是`config/embedded_root_bcdns.json`。

```json
{
  "server_address":"grpc://0.0.0.0:8090"
}
```

使用`register-bcdnsservice`注册BCDNS服务：

```
relayer:> register-bcdnsservice --bcdnsType embedded --propFile /path/to/config/embedded_root_bcdns.json
success
```

- **BCDNS签发域名证书**

`apply-domain-name-cert`用于申请域名证书，`oidFilePath`指向`generate-relayer-account`生成的`public_key.pem`，参数`domain`则代表要申请的区块链域名：

```
relayer:> apply-domain-name-cert --applicantOidType X509_PUBLIC_KEY_INFO --oidFilePath /path/to/public_key.pem --domain eth.web3.01
your receipt is 6165148a...da3781a
```

- **查询域名证书申请结果**

`query-domain-cert-application-state`用于查询指定区块链域名的证书申请状态：

```
relayer:> query-domain-cert-application-state --domain eth.web3.01
application finished: apply_success
```

- **查询域名证书**

`query-domain-name-cert-from-bcdns`用于从BCDNS查询指定域名的证书信息：

```
relayer:> query-domain-name-cert-from-bcdns --domain eth.web3.01
```

同样地，申请域名`eth.web3.02`备用。推荐把`eth.web3.01`对应到`eth01`，把`eth.web3.02`对应到`eth02`，这样域名、BBC配置文件、链RPC和Beacon API之间的对应关系更清晰。

### 注册链

通过CLI配置区块链到Relayer。下面先以发送链`eth.web3.01`为例：`domain`指定刚申请的域名，区块链类型`product`填写`ethereum2`，`blockchainId`随意指定但不能重复，`pluginServerId`填写上面注册PluginServer时使用的ID，`confFile`填写第2.4节准备的BBC配置文件。

常用参数含义如下：

| 参数 | 含义 |
| --- | --- |
| `domain` | 区块链域名，例如`eth.web3.01` |
| `product` | 链类型，Ethereum v2填写`ethereum2` |
| `blockchainId` | Relayer内部链实例ID，不能重复 |
| `pluginServerId` | 第2.3节注册PluginServer时指定的ID |
| `confFile` | 第2.4节准备的BBC配置文件路径 |

`add-blockchain-anchor`用于向系统添加一个指定的区块链配置：

```
relayer:> add-blockchain-anchor --domain eth.web3.01 --product ethereum2 --blockchainId eth01.id --pluginServerId myps.id --confFile /path/to/eth01-bbc.json
```

接收链`eth.web3.02`也需要注册。若使用两条独立私链，`confFile`应指向`eth02`对应的BBC配置文件：

```
relayer:> add-blockchain-anchor --domain eth.web3.02 --product ethereum2 --blockchainId eth02.id --pluginServerId myps.id --confFile /path/to/eth02-bbc.json
```

如果为了快速验证而在同一条私链上注册两条逻辑链，也建议准备两份BBC配置文件，并至少使用不同的`privateKey`，避免部署合约或发送交易时发生nonce冲突。

### 部署合约

注册V1版本链，也就是支持安全跨链的异构链，要求先手动部署BBC相关合约，这是为了方便将AM合约地址填入区块链信任锚（BTA）中，作为后续验证跨链消息的依据。

```
setup-bbccontracts --product ethereum2 --blockchainId eth01.id
```

> [!NOTE]  
> 这一步会执行比较久的时间，因为链出块时间默认是12s，因此这里请耐心等待。命令本身可能长时间没有持续输出，可以同时查看PluginServer中对应链的BBC日志，确认合约部署是否还在推进。

执行完成之后可以通过CLI查询合约地址：

```
relayer:> get-blockchain-contracts --product ethereum2 --blockchainId eth01.id
{"am_contract":"0xb2eb55...a755743","ptc_contract":"0xa462b7...634f7f","sdp_contract":"0xe47f9a...4f09","state":"DEPLOY_FINISHED"}
```

### 构造PTC背书配置

首先运行下面命令，获取到Committee PTC的信任根：

```
get-ptc-trust-root --ptcServiceId myptc --showNetworkInfo true  --showVerifyAnchors true
```

得到类似下面结果：

```
network info: {
	"committee_id":"default",
	"nodes":[
		{
			"endpoint":"grpcs://172.16.0.50:10080",
			"node_id":"node1",
			"tls_cert":"-----BEGIN CERTIFICATE-----\nMIIDoTCCAomgA...6o9JYouD2E\n-----END CERTIFICATE-----\n"
		},
		{
			"endpoint":"grpcs://172.16.0.50:10180",
			"node_id":"node2",
			"tls_cert":"-----BEGIN CERTIFICATE-----\nMIIDoTCCAo...3JQSgx6o9JYouD2E\n-----END CERTIFICATE-----\n"
		},
		{
			"endpoint":"grpcs://172.16.0.50:10280",
			"node_id":"node3",
			"tls_cert":"-----BEGIN CERTIFICATE-----\nMIIDoTCCAo...JYouD2E\n-----END CERTIFICATE-----\n"
		},
		{
			"endpoint":"grpcs://172.16.0.50:10380",
			"node_id":"node4",
			"tls_cert":"-----BEGIN CERTIFICATE-----\nMIIDoTCCAo...6o9JYouD2E\n-----END CERTIFICATE-----\n"
		}
	]
}
verify-anchors info: {
	"0":{
		"anchors":[
			{
				"node_id":"node1",
				"node_public_keys":[
					{
						"key_id":"default",
						"public_key":"-----BEGIN PUBLIC KEY-----\nMFYwEAYHKoZ...BrLWB/sQ==\n-----END PUBLIC KEY-----\n",
						"rawPublicKey":"MFYwEAYHKoZ...c16BrLWB/sQ=="
					}
				]
			},
			{
				"node_id":"node2",
				"node_public_keys":[
					{
						"key_id":"default",
						"public_key":"-----BEGIN PUBLIC KEY-----\nMFYwEAYHKo...AzqYoesSuw==\n-----END PUBLIC KEY-----\n",
						"rawPublicKey":"MFYwEAYHKoZIzj0CAQ...qQeR/6t1XVfb0qAzqYoesSuw=="
					}
				]
			},
			{
				"node_id":"node3",
				"node_public_keys":[
					{
						"key_id":"default",
						"public_key":"-----BEGIN PUBLIC KEY-----\nMFYwEAYHKoZIzj...NWOXQ==\n-----END PUBLIC KEY-----\n",
						"rawPublicKey":"MFYwEAYHKoZIzj0CA...HNWENWOXQ=="
					}
				]
			},
			{
				"node_id":"node4",
				"node_public_keys":[
					{
						"key_id":"default",
						"public_key":"-----BEGIN PUBLIC KEY-----\nMFYwEAYHKo...jhuV4rvF6zaHcgTa+w==\n-----END PUBLIC KEY-----\n",
						"rawPublicKey":"MFYwEAYHKoZI...F6zaHcgTa+w=="
					}
				]
			}
		],
		"committee_id":"default"
	}
}
```

构造下面这样的配置文件endorse_root.json。`node_id`、`key_id`都需要和上面json一致，`public_key`则是上面的PEM格式公钥，也就是验证Committee签名的公钥。本文采用四节点3/4策略：四个节点都设置为`required=false`，`policy.threshold`设置为`>2`，表示至少3个委员会节点背书成功才算通过。

> [!IMPORTANT]   
>
> 本文只描述四节点Committee PTC路线。如果这里没有看到`node1`到`node4`四个节点，请先回到第2.5节修正Committee PTC环境，不要继续注册BTA/TpBTA。

```
{
  "committee_id": "default",
  "endorsers": [
    {
      "node_id": "node1",
      "node_public_key": {
        "key_id": "default",
        "public_key": "-----BEGIN PUBLIC KEY-----\nMFYwEAYHKoZIzj0CAQY...FYbXcc16BrLWB/sQ==\n-----END PUBLIC KEY-----\n"
      },
      "required": false
    },
    {
      "node_id": "node2",
      "node_public_key": {
        "key_id": "default",
        "public_key": "-----BEGIN PUBLIC KEY-----\nMFYwEAYHK...oesSuw==\n-----END PUBLIC KEY-----\n"
      },
      "required": false
    },
    {
      "node_id": "node3",
      "node_public_key": {
        "key_id": "default",
        "public_key": "-----BEGIN PUBLIC KEY-----\nMFYwEAYHKoZ...HNWENWOXQ==\n-----END PUBLIC KEY-----\n"
      },
      "required": false
    },
    {
      "node_id": "node4",
      "node_public_key": {
        "key_id": "default",
        "public_key": "-----BEGIN PUBLIC KEY-----\nMFYwEAYHK...HcgTa+w==\n-----END PUBLIC KEY-----\n"
      },
      "required": false
    }
  ],
  "policy": {
    "threshold": ">2"
  }
}
```

下面是BTA/TpBTA注册过程中的核心交互关系：

```mermaid
sequenceDiagram
    participant CLI as Relayer CLI
    participant R as Relayer
    participant C as Committee PTC
    participant B as Embedded BCDNS
    participant E as Ethereum v2 链
    CLI->>E: 读取Beacon状态并构造subject identity
    CLI->>R: 构造Committee背书扩展
    CLI->>R: build-btav1生成BTA
    CLI->>C: register-tp-bta提交BTA
    C->>E: 通过HCDVS验证链状态
    C-->>CLI: 返回已背书的TpBTA
    CLI->>B: upload-tp-bta公开TpBTA
    R->>B: 后续按域名查询TpBTA
```

### 构造BTA拓展信息

Relayer CLI运行下面命令，注意修改endorseRootFile路径：

```
construct-extension-in-bta-for-committee-ptc --senderDomain eth.web3.01 --endorseRootFile /path/to/endorse_root.json
```

会得到一个*base64 结构(1)*，拷贝下来备用。

### 构造BTA

首先通过运行ETH2插件提供的小工具，来生成区块链要填入BTA的锚定信息，这里需要使用JDK21运行，注意`ethereum2-acb-plugin-1.0.0-plugin.jar`的路径，这里一共有三个参数，依次为：

- Beacon 节点RPC地址，这里改为自己私有链的地址；
- private-net，接入Ethereum的类型，这里是private-net，我们也支持mainnet、holesky等；
- 最后是获取配置的slot，这里一般是用最新head slot即可，可以通过Dora或者[Beacon RPC](https://ethereum.github.io/beacon-APIs/#/Beacon/getBlockHeader)查询。注意该slot必须来自当前要注册的那条链的Beacon API。

```
java -cp /path/to/plugins/ethereum2-acb-plugin-1.0.0-plugin.jar \
  com.alipay.antchain.bridge.plugins.ethereum2.tools.EthBbcTools \
  buildEthSubjectIdentity http://127.0.0.1:33001 private-net <head-slot> > eth01-subject-identity.txt
```

这里会保存一个Base64到`eth01-subject-identity.txt`，这个Base64会被填在BTA的subject identity字段。为`eth.web3.02`构造BTA时，需要改用`eth02`的Beacon API地址和slot，并保存为另一份文件。

再运行下面命令，构造BTA，subjectIdentityBase64填入上面`eth01-subject-identity.txt`的内容，注意subjectIdentityBase64的内容会比较长，extensionBase64填入之前的base64 (1)，domainOwnerPrivateKeyFile、domainOwnerPublicKeyFile则对应relayer cc_certs下面的密钥，注意修改路径：

```
build-btav1 --blockchainDomain eth.web3.01 --subjectProduct ethereum2 --signAlgo ED25519 --subjectIdentityBase64 ewoJImN1cnJl...TNaV0l6In0= --extensionBase64 eyJlb...z09In0= --ptcServiceId myptc --domainOwnerPrivateKeyFile /path/to/acb-relayer/cc_certs/private_key.pem --domainOwnerPublicKeyFile /path/to/acb-relayer/cc_certs/public_key.pem
```

运行之后拿到Base64格式的BTA，保存待用。

### 注册TpBTA

使用上面最后BTA的base64结果，作为下面命令的参数rawBase64Bta：

```
register-tp-bta --ptcServiceId myptc --rawBase64Bta Kg8gZZ...AHsAr3CA==
```

### 上传TpBTA到BCDNS

执行下面命令，将TpBTA公开到BCDNS，这样其他Relayer也都可以获取到该TpBTA，用于接收链合约中的验证过程。

```
upload-tp-bta --senderDomain eth.web3.01
```

### 启动区块链跨链服务

通过CLI工具启动Relayer对于该链的监听、转发等服务，统一称为Anchor服务。

```
start-blockchain-anchor --product ethereum2 --blockchainId eth01.id
```

启动的区块链，Relayer会对其启动Anchor服务，扫描注册之后的每个高度，可以通过CLI工具查看当前扫描的高度。

```
relayer:> get-blockchain-heights --product ethereum2 --blockchainId eth01.id
{
	"crosschainTaskBlockHeight":{
		"gmtModified":"2023-12-27 19:20:23",
		"height":2096510
	},
	"latestBlockHeight":{
		"gmtModified":"2023-12-27 19:20:23",
		"height":2096511
	}
}
```

同样地，需要对`eth.web3.02`/`eth02.id`重复“部署合约、构造BTA拓展信息、构造BTA、注册TpBTA、上传TpBTA、启动Anchor服务”这些步骤。若使用同一条物理私链承载两条逻辑链，也会部署两套系统合约；在AntChainBridge跨链系统中，参与跨链的是以域名为ID的逻辑链。

Anchor启动后，建议观察几分钟再进入Demo。能够看到`crosschainTaskBlockHeight`持续接近`latestBlockHeight`，说明Relayer已经在扫描该链；如果高度长期不动，应先查看PluginServer、Committee PTC和Relayer日志，不要急着重发业务消息。

# 4. 执行Demo🔎

下面将要尝试从`eth.web3.01`的智能合约发送一段消息到`eth.web3.02`的智能合约。

## 4.0 Demo前置条件

开始部署Demo合约前，先确认：

- `eth.web3.01`和`eth.web3.02`都已注册到Relayer。
- 两条链都已经执行`setup-bbccontracts`，并能查到AM、SDP、PTC系统合约地址。
- 两条链的BTA/TpBTA都已注册并上传到Embedded BCDNS。
- 两条链的Anchor（锚定服务）都已经启动，高度正在推进。
- MetaMask已分别添加`eth01`和`eth02`网络，并导入用于部署Demo合约的账户。

### 准备合约

首先，给出消息发送合约和消息接收合约的代码。

- 发送合约

  ```solidity
  pragma solidity ^0.8.0;
  
  interface ProtocolInterface {
      function sendMessage(
          string calldata _destination_domain,
          bytes32 _receiver,
          bytes calldata _message
      ) external;
  
      function sendUnorderedMessage(
          string calldata _destination_domain,
          bytes32 _receiver,
          bytes calldata _message
      ) external;
  }
  
  contract SenderContract {
      address sdp_address;
  
      function setSdpMSGAddress(address _sdp_address) public {
          sdp_address = _sdp_address;
      }
  
      function send(
          bytes32 receiver,
          string memory domain,
          bytes memory _msg
      ) public {
          ProtocolInterface sdp = ProtocolInterface(sdp_address);
          sdp.sendMessage(domain, receiver, _msg);
      }
  
      function sendUnordered(
          bytes32 receiver,
          string memory domain,
          bytes memory _msg
      ) public {
          ProtocolInterface sdp = ProtocolInterface(sdp_address);
          sdp.sendUnorderedMessage(domain, receiver, _msg);
      }
  }
  ```

  

- 接收合约

  ```solidity
  pragma solidity ^0.8.0;
  
  contract ReceiverContract {
      bytes last_msg;
      bytes last_uo_msg;
  
      event amNotify(string key, bytes32 value, string enterprise);
  
      function recvMessage(
          string memory domain_name,
          bytes32 author,
          bytes memory message
      ) public {
          require(message.length != 32, "32B");
          last_msg = message;
          emit amNotify(domain_name, author, string(message));
      }
  
      function getLastMsg() public view returns (bytes memory) {
          return last_msg;
      }
  
      function recvUnorderedMessage(
          string memory domain_name,
          bytes32 author,
          bytes memory message
      ) public {
          require(message.length != 32, "32B");
          last_uo_msg = message;
          emit amNotify(domain_name, author, string(message));
      }
  
      function getLastUnorderedMsg() public view returns (bytes memory) {
          return last_uo_msg;
      }
  }
  ```

  打开[Remix](https://remix.ethereum.org/)，关于Remix的使用，请参考官方[教程](https://remix-ide.readthedocs.io/en/latest/)，这里不对基本操作做过多的介绍。

  将上述代码分别创建一个文件比如`SenderContract.sol`和`ReceiverContract.sol`并拷贝进去。使用Remix分别编译两个合约、并选择“Injected Provider - MetaMask”作为ENVIRONMENT，部署合约到私有链，**注意不要使用注册区块链的私钥**。

  部署完成后，对于`SenderContract.sol`，需要完成一次配置操作：

  在Remix调用`SenderContract.sol`实例的`setSdpMSGAddress`方法，将`eth.web3.01`通过`get-blockchain-contracts`拿到的`sdp_contract`地址作为参数即可，比如上面例子的`0xe47f9a...4f09`。文档中的地址做了省略展示，实际调用时必须填完整20字节合约地址。

推荐部署关系如下：

- `SenderContract`部署在发送链，也就是`eth.web3.01`对应的`eth01`。
- `ReceiverContract`部署在接收链，也就是`eth.web3.02`对应的`eth02`。
- `SenderContract.setSdpMSGAddress`只填写发送链`eth.web3.01`的SDP合约地址，不要填接收链的SDP地址。

### 配置授权

Relayer的Anchor服务会对发送的跨链消息进行监听，并发送给接收链，这里会校验发送链的权限，如果无权限，则会失败。

授权可以理解为：“允许`eth.web3.01`上的某个发送合约，向`eth.web3.02`上的某个接收合约发送跨链消息”。这个授权是合约到合约级别的，两个地址都必须填部署后的真实合约地址。

通过CLI，完成合约-合约级别授权：

```
relayer:> add-cross-chain-msg-acl --grantDomain eth.web3.01 --grantIdentity 0x320282...Cbc79a --ownerDomain eth.web3.02 --ownerIdentity 0x6f0E88...25979
```

在上面命令中，`grantDomain`为发送链域名，`grantIdentity`为发送合约地址，这里替换成你部署的合约地址，`ownerDomain`为接收链域名，`ownerIdentity`为接收合约地址，这里替换成你部署的合约地址。示例地址中间使用了省略号，真实命令不能带省略号。

### 发送消息

`SenderContract.sol`有接口`sendUnordered`，用来发送无序的跨链消息。

发送之前你需要准备三个参数：

- receiver：接收合约的地址，这里为bytes32，因为在跨链中，所有账户地址都需要表达为32Bytes。以太坊合约地址本身是20Bytes，所以要在前面补12Bytes的`0x00`，概念上类似`0x0000000000000000000000006f0E88...25979`。实际输入时不能带省略号，应把你的接收合约地址去掉`0x`后拼到24个`0`后面，最终得到完整64位十六进制值。

- domain：接收域名，这里是`eth.web3.02`。

- _msg：发送的消息，这里是bytes类型，需要填入Hex格式。比如下面这个值做了省略展示，完整值解出来是`Hello from AntChain Bridge.`；实际操作时可以用任意短文本转换成完整Hex，也可以直接填一个更短的测试值，例如`0x68656c6c6f`。

  ```
  0x48656c...67652e
  ```

然后，使用Remix调用发送合约的`sendUnordered`接口，发送跨链消息。第一次验证建议先使用无序消息，因为无序消息不依赖跨链通道顺序状态，排查路径更短。

### 查看接收结果

接收合约的`recvUnorderedMessage`方法会被接收链的SDP合约调用，以传递跨链消息。

调用接收合约的`getLastUnorderedMsg`，可以看到接收到的信息，依然是hex值，解出来后，可以看到消息字符串。

建议按三层确认结果：

- 合约层：在接收链调用`ReceiverContract.getLastUnorderedMsg()`，确认消息内容已经更新。
- Relayer层：查询`sdp_msg_pool`和`sdp_msg_archive`，查看`tx_hash`、`tx_success`、`tx_fail_reason`等字段。
- 链上交易层：用目标链交易哈希到执行层RPC或区块浏览器中确认交易执行成功。

如果接收合约没有变化，优先按上面三层定位，不要直接重启全部服务。

# 5. Q&A🔎

#### 1. Ethereum v2插件验证BLS签名要求GLIBCXX_3.4.21，需要升级GCC并更新glibstdc++.6的软链接。

如果Committee PTC运行出现类似下述日志，那么请升级您环境的GCC版本，推荐gcc8.x。

```
2025-01-03 15:07:38.392 [grpc-default-executor-1] ERROR c.a.a.b.p.c.node.server.CommitteeNodeServiceImpl -
                commit anchor state with height 62272 and hash 54863d4b...e9e4888 for domain eth.web3.01 failed with unexpected error:
java.lang.UnsatisfiedLinkError: /tmp/blst@15533889795096216357/libblst.so: /lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found (required by /tmp/blst@15533889795096216357/libblst.so)
        at java.base/jdk.internal.loader.NativeLibraries.load(Native Method)
        at java.base/jdk.internal.loader.NativeLibraries$NativeLibraryImpl.open(NativeLibraries.java:331)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:197)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:139)
        at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2418)
        at java.base/java.lang.Runtime.load0(Runtime.java:852)
        at java.base/java.lang.System.load(System.java:2025)
        at supranational.blst.blstJNI.<clinit>(blstJNI.java:42)
        at java.base/java.lang.Class.forName0(Native Method)
        at java.base/java.lang.Class.forName(Class.java:421)
        at java.base/java.lang.Class.forName(Class.java:412)
        at tech.pegasys.teku.bls.impl.blst.BlstLoader.loadBlst(BlstLoader.java:37)
        at tech.pegasys.teku.bls.impl.blst.BlstLoader.<clinit>(BlstLoader.java:32)
        at tech.pegasys.teku.bls.BLS.resetBlsImplementation(BLS.java:56)
        at tech.pegasys.teku.bls.BLS.<clinit>(BLS.java:48)
        at tech.pegasys.teku.bls.BLSSignatureVerifier$1.verify(BLSSignatureVerifier.java:34)
        at com.alipay.antchain.bridge.plugins.ethereum2.core.EthConsensusStateData.validate(EthConsensusStateData.java:135)
        at com.alipay.antchain.bridge.plugins.ethereum2.EthereumHcdvsService.verifyAnchorConsensusState(EthereumHcdvsService.java:56)
        at com.alipay.antchain.bridge.ptc.committee.node.service.impl.EndorserServiceImpl.commitAnchorState(EndorserServiceImpl.java:203)
        at com.alipay.antchain.bridge.ptc.committee.node.server.CommitteeNodeServiceImpl.commitAnchorState(CommitteeNodeServiceImpl.java:219)
        at com.alipay.antchain.bridge.ptc.committee.grpc.CommitteeNodeServiceGrpc$MethodHandlers.invoke(CommitteeNodeServiceGrpc.java:718)
        at io.grpc.stub.ServerCalls$UnaryServerCallHandler$UnaryServerCallListener.onHalfClose(ServerCalls.java:182)
        at io.grpc.PartialForwardingServerCallListener.onHalfClose(PartialForwardingServerCallListener.java:35)
        at io.grpc.ForwardingServerCallListener.onHalfClose(ForwardingServerCallListener.java:23)
        at io.grpc.ForwardingServerCallListener$SimpleForwardingServerCallListener.onHalfClose(ForwardingServerCallListener.java:40)
        at io.grpc.Contexts$ContextualizedServerCallListener.onHalfClose(Contexts.java:86)
        at io.grpc.internal.ServerCallImpl$ServerStreamListenerImpl.halfClosed(ServerCallImpl.java:356)
        at io.grpc.internal.ServerImpl$JumpToApplicationThreadServerStreamListener$1HalfClosed.runInContext(ServerImpl.java:861)
        at io.grpc.internal.ContextRunnable.run(ContextRunnable.java:37)
```

排查思路：

- 先确认报错是否发生在Committee PTC或HCDVS验证BLS签名时。
- 使用`strings /path/to/libstdc++.so.6 | grep GLIBCXX_3.4.21`确认当前动态库是否包含所需版本。
- 升级GCC/libstdc++后，确认Java进程实际加载的是新的`libstdc++.so.6`，必要时调整`LD_LIBRARY_PATH`或系统软链接。

#### 2. Kurtosis启动以太坊私链时提示`permission denied /var/run/docker.sock`怎么办？

这是Docker权限问题，不是以太坊链配置问题。先确认当前用户是否能执行：

```bash
docker ps
```

如果这里也失败，请先修复Docker权限，例如将当前用户加入Docker用户组、重新登录会话，或者切换到具备Docker权限的用户后再执行Kurtosis启动命令。不要在这个阶段去改Relayer、BBC配置或BTA，它们还没有参与链启动。

#### 3. `light_client/updates`返回`version = fulu`怎么办？

这说明私链fork形态已经进入Fulu，而当前教程使用的`ethereum2`插件链路主要消费Deneb形态。排查顺序如下：

- 回到`network_params.yaml`，确认`deneb_fork_epoch: 0`。
- 确认`electra_fork_epoch`和`fulu_fork_epoch`被设置为足够大的值。
- 重建私链，而不是只重启Relayer。
- 重建后重新运行`EthBbcTools getEth2Config`，更新BBC配置里的`eth2ChainConfig`。

#### 4. `No partialUpdate available for period 0`是不是一定失败？

不一定。如果链刚启动，light client update可能需要等待一段时间。先观察下面几项：

- EL区块号是否持续增长。
- Beacon head slot是否持续增长。
- `finalized.epoch`是否已经离开`0`。
- 稍等一段时间后再次请求`/eth/v1/beacon/light_client/updates?start_period=0&count=1`。

如果区块、slot、finality都正常推进，通常等待后会出现可用update。如果finality长期不推进，优先修链配置和客户端组合。

#### 5. `finalized.epoch`长期停留在`0`怎么办？

这说明链还不能作为当前`ethereum2`插件的可信源链。此时继续做BBC部署、BTA构造、TpBTA注册，很可能只是把不可用状态写进Relayer。建议回到第2.4节逐项检查：

- 客户端组合是否使用推荐的`geth + lodestar v1.36.0`。
- fork是否固定为Deneb-only。
- validator是否正常出块并参与证明。
- 两条链的端口是否连到了正确的Beacon API，而不是误连到另一条链。

#### 6. 重建私链后，原来的`eth2ChainConfig`还能继续用吗？

不能。只要私链被重建，`genesis_time`、`genesis_validators_root`、fork版本、远端spec等都有可能变化。遇到下面现象时，优先重新生成`eth2ChainConfig`并更新BBC配置：

- BTA构造或验证失败。
- HCDVS校验锚定状态失败。
- Relayer启动Anchor后反复提交失败。
- 同一份BBC配置被复制给了另一条链。

#### 7. 遇到`sync committee signature is invalid`如何排查？

这个错误通常不是“链没启动”，而是验证侧看到的sync committee、signature slot或period边界与生成侧不一致。建议按下面顺序定位：

- 确认BBC配置中的`beaconApiUrl`、`eth2ChainConfig`和当前链是一一对应的。
- 重新用当前链的Beacon API生成`eth2ChainConfig`。
- 构造BTA subject identity时，slot要来自同一条链，并且尽量避开sync committee period切换边界。
- 确认PluginServer和Committee PTC安装的是同一版本、同一套`ethereum2`插件。
- 如果问题稳定发生在period尾部，优先确认当前使用的插件版本是否支持period boundary、signature slot和committee切换这些边界场景。

#### 8. `setup-bbccontracts`或后续交易提示nonce相关错误怎么办？

常见原因是多个链配置、多个Relayer任务或MetaMask测试交易复用了同一个私钥。处理思路：

- 为`eth01`和`eth02`分别配置不同的`privateKey`。
- 注册链、部署业务合约、手动测试交易尽量使用不同账户。
- 如果已经发生nonce冲突，先停止相关Anchor任务，确认链上账户nonce，再换用干净账户或清理未确认交易后重试。

#### 9. 跨链消息发出后，接收合约没有收到怎么办？

先把问题分层，不要直接重启所有组件：

- 合约层：确认`SenderContract`配置的是发送链的`sdp_contract`地址，`receiver`已按32Bytes格式补齐，`domain`填写接收链域名，例如`eth.web3.02`。
- 权限层：确认已经执行`add-cross-chain-msg-acl`，发送合约地址和接收合约地址都填写正确。
- Anchor层：确认`eth.web3.01`和`eth.web3.02`的Anchor服务都已经启动，`get-blockchain-heights`高度在推进。
- 数据层：查询Relayer数据库的`sdp_msg_pool`和`sdp_msg_archive`，查看`tx_hash`、`tx_fail_reason`，再根据失败原因定位是链交易失败、ACL失败、合约执行失败还是验证失败。

#### 10. `setup-bbccontracts`长时间没有输出怎么办？

`setup-bbccontracts`需要在链上部署AM、SDP、PTC等BBC系统合约，Ethereum v2私链出块较慢时，这一步可能持续数分钟且CLI没有连续输出。建议按下面顺序确认：

- 查看PluginServer的BBC日志，路径通常类似`log/bbc/ethereum2/<domain>.log`。
- 用`get-blockchain-contracts --product ethereum2 --blockchainId <id>`查询部署状态。
- 确认BBC配置中的`url`、`beaconApiUrl`、`privateKey`都对应当前链。
- 如果日志显示nonce冲突，按第8个问题处理账户和交易状态。

只要日志仍在推进，就不要重复执行多次部署命令，避免同一个账户产生更多待确认交易。

#### 11. 为什么PTC证书要使用`X509_PUBLIC_KEY_INFO`？

本文使用Embedded BCDNS申请PTC证书时，推荐使用默认的`X509_PUBLIC_KEY_INFO`（X.509公钥信息）身份类型。这样Embedded BCDNS可以直接从证书主体中读取验证所需的公钥信息。

不要在本文路线中使用`BID`身份类型。`BID`路线需要额外的主体信息解析条件；如果环境没有完整配置这些条件，上传PTC trust root时可能无法从证书主体中取到公钥，后续Committee PTC注册会失败。

#### 12. 四节点背书不足或TpBTA未生效怎么办？

先确认问题发生在哪一层：

- 节点层：四个Committee Node是否都在运行，端口是否可访问。
- 插件层：四个Committee Node是否都安装同一份`ethereum2`插件。
- 背书根层：`endorse_root.json`是否包含`node1`到`node4`四个节点，且`policy.threshold`是否为`>2`。
- TpBTA层：`register-tp-bta`是否成功，`upload-tp-bta --senderDomain <domain>`是否已执行。
- BCDNS层：Embedded BCDNS中是否能查询到对应发送域名的TpBTA。

四节点策略下，至少3个节点背书通过才符合本文路线。如果只启动了1个或2个节点，不要通过降低阈值绕过，应回到第2.5节补齐四节点环境。

#### 13. Embedded BCDNS表缺失时会表现成什么？

如果只导入Relayer主表，而没有导入Embedded BCDNS表，常见现象包括：

- PTC trust root上传失败。
- 域名证书、TpBTA或BCDNS service查询异常。
- Committee Node或Relayer日志中出现`embedded_bcdns_*`表不存在。

处理方式是回到第2.1节，导入Embedded BCDNS JDBC DDL，然后重新检查Relayer和Committee PTC的BCDNS相关配置。已经写入一半的注册状态不要盲目继续叠加，先确认数据库表结构完整。