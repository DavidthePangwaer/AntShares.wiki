小蚁区块链白皮书

用于数字资产登记、交易的区块链
Block Chain for Digital Asset Registration & Transaction
 
v1.1

2016.6
网站：www.antshares.com  邮箱：contact@antshares.com 
导读
Introduction
第1章“概述”是对小蚁区块链的高层次描述，适合任何人士阅读。
The first chapter "outline" is the high level description of the Antshares, which is suitable for any person to read.

第2-7章为小蚁区块链的技术实现方案的逻辑描述，适合对区块链技术有一定了解的人士阅读。
Chapter 2-7 is the description of the technical scheme of the Antshares, which is suitable for people who have a little understanding of the block chain technology.

小蚁区块链为开源系统，遵循MIT开源协议。代码托管于：https://github.com/antshares/antshares
The Antshares is open source system, which follows the MIT open source protocol. Code is hosted in:
https://github.com/antshares/antshares

 

目录Contents
1	概述Outline	0
1.1	什么是小蚁区块链What Are The Antshares	0
1.2	什么是区块链技术What Is The Blockchain Technology	0
1.3	区块链技术的核心The Core of The Blockchain Technology	0
1.3.1	通过数字签名对事务内容、有效性达成分布式共识Reach a Consensus About Content and Effectiveness by Digital Signatures	0
1.3.2	通过共识机制对事务顺序达成分布式共识Reach a Distributed Consensus About The Transaction Sequences by Consensus Mechanism	0
1.3.3	通过散列算法对历史数据达成分布式共识Reach a Distributed Consensus About The Historical Data by Hash Algorithm	0
1.3.4	对计算结果达成分布式共识Reach a Distributed Consensus About The Calculated Results	0
1.4	小蚁区块链的设计目标Design Goal of The Antshares	0
1.4.1	合规对接实体世界Interface With The Real World	0
1.4.2	最终性Lateness	0
1.4.3	可扩展性与分层Extendibility and Hierarchy	0
1.5	小蚁区块链的应用场景：Application Scenarios of Antshares:	0
1.5.1	股权众筹Equity-based Crowdfunding	0
1.5.2	P2P网贷P2PLending	0
1.5.3	员工持股激励Employee Share-Motivation	0
1.5.4	签署电子合同Electronic Contract Signing	0
1.5.5	其他Other Case	0
1.6	小蚁区块链的设计思想Designing of Antshares Block Chain	0
1.6.1	权力的去中心化 vs 事务的去中心化Decentralization of Right vs Decentralization of Transaction	0
1.6.2	清算型区块链 vs 日志型区块链Liquidating Type of Blockchain vs Journaling Type of Blockchain	0
1.6.3	平行金融系统 vs 对接金融系统Parallel Financial System vs Interface Financial System	0
1.7	小蚁区块链的特点Features of the Antshares	0
1.7.1	合规对接实体金融Regulation Compliance For Interface with the Real World	0
1.7.2	去中心化的“超导交易”Decentralized Flash Trading	0
1.7.3	熟悉的用户体验：普通用户无需持有小蚁/登记券；使用查询和支付两个“密码”Familiar User Experience: Possession of Antshares/Antcoins is not necessary for users; Query Password & Trade Password	0
1.8	法律与合规Law & Regulations	0
2	用户系统User system	0
2.1	私钥、公钥、地址、账户、账户地址Private Key, Public Key, Address, Account, Account Address	0
2.2	身份认证The Identity Authentication	0
2.3	隐私保护——公开地址 vs 隐私地址Privacy Protection: Public Address vs Private Address	0
3	资产Asset	0
3.1	原生资产Primary Asset	0
3.1.1	小蚁 AntShare，缩写为ANS The Antshares, ANS	0
3.1.2	登记券 AntCoin，缩写为ANC The Antcoin, ANC	0
3.2	用户发行资产Issuing Asset	0
3.2.1	货币Currency	0
3.2.2	股权类资产Equity-like Asset	0
3.2.3	债权类资产 Debt-like Asset	0
3.2.4	其它资产Other Asset	0
4	交易类型Transaction Type	0
4.1	资产相关交易Transactions of Assets	0
4.1.1	资产创设Asset Creation	0
4.1.2	资产分配Asset Allocation	0
4.1.3	资产变更、注销、冻结Change, Write Off, Freeze Asset	0
4.2	转移、交换资产相关交易Transfer or Exchange Asset Transactions	0
4.2.1	合同交易Contract Transaction	0
4.2.2	委托交易Agent Transaction	0
4.3	记账相关交易Bookkeeping-related Transactions	0
4.3.1	登记、撤回候选记账人Registeration & Withdrawal of Candidate Bookkeepers	0
4.3.2	选举记账人Election of Bookkeepers	0
4.4	交易费用Transaction Fee	0
4.4.1	基本字节费The Basic Byte Fee	0
4.4.2	附加服务费The Additional Service Fee	0
5	记账机制Bookkeeping Mechanism	0
5.1	区块链Block Chain	0
5.2	共识机制——中性记账Consensus-Neutral Bookkeeping	0
5.2.1	中性记账的特点Feature of the Neutral Bookkeeping	0
5.2.2	选举记账人Election of The Bookkeeper	0
5.2.3	对区块随机数达成共识Consensus on Block Random Number	0
5.2.4	对区块所包含的交易达成共识Consensus on the Transactions Contained in Block	0
5.2.5	对登记券分配达成共识Consensus on Allocation of The Antcoins	0
6	分配机制Allocation Mechanism	0
6.1	小蚁分配方案Allocation Mechanism of The Antshares	0
6.2	登记券分配机制Allocation Mechanism of The Antcoins	0
7	周边生态Eco-system	0
7.1	交易所Exchange	0
7.2	钱包Wallet	0
7.3	众筹、P2P网贷Crowd-Funding，P2P Lending	0
8	总结Conclusion	0
 
1	概述Outline
1.1	什么是小蚁区块链What Are the Antshares
小蚁区块链是基于区块链技术，将实体世界的资产进行数字化，形成数字资产，并通过点对点网络进行登记存管、转让交易、清算交收的去中心化分布式总账协议。
Antshares is decentralized and distributed network protocol which is based on blockchain technology. People can use it to digitalize assets or shares, and accomplish some financial business through peer-to-peer network such as registration and issuing, make transactions, settlement and payment.
小蚁区块链使用电子凭证来记录数字资产。小蚁区块链中的电子凭证作为一种通用的底层数据，可以用于记录股权、期权、债权、积分、基金份额、仓单、应收款等各种权利，用于股权众筹、员工持股计划、P2P借贷、积分、私募基金、供应链金融等领域。
Antshares use electronic certificate to record digital assets. This certificate as common underlying data can be used to record all kinds of rights such as shares, options, debts, bonus points, fund portions, warehouse receipts, and receivables. It can be applied in equity-based crowdfunding, P2P lending, bonus point system, private funds, supply chain finance and other fields.

1.2	什么是区块链技术What Is the Blockchain Technology
区块链（Blockchain）一词来源于比特币。中本聪在比特币白皮书中提到了“chain of blocks”，随后在其发布的第一版比特币程序中，把保存交易数据的目录命名为了blockchain。最初blockchain仅指比特币的历史交易数据。随着各种加密数字货币（crypto-currency）纷纷采用blockchain命名其交易数据目录，blockchain逐渐被用来指代各种加密数字货币的历史交易数据。
从2015年开始，国际主流金融机构开始陆续研究比特币、Ripple等类似的系统。这些金融机构把比特币等类似系统的底层技术和上层业务做了分离，并用blockchain technology来指代这套底层技术组合。区块链技术不是单项的技术创新，而是数种现有技术的技术组合。是工程学而非基础科学意义上的创新。一般来说，区块链用到了了密码学、网络拓扑学、一致性算法、博弈论等基础学科的知识，并在这些基础学科知识上实现了工作量证明、权益证明、智能合约、闪电网络、侧链等技术模块。
Blockchain the term comes from the Bitcoin. Satoshi Nakamoto referred to the "chain of blocks" in the Bitcoin white paper, and then named the catalogue of the transaction data after blockchain in the first edition of the Bitcoin program he released. At first the blockchain only referred to the historical transaction data of the Bitcoin. With various crypto-currency having named their catalogue of the transaction data as blockchain, blockchain has been used to refer to the historical transactions by a variety of crypto-currency.
Since 2015, the international mainstream financial institutions began to research the Bitcoin, Ripple and other similar systems. These financial institutions separated the underlying technology from upper business of the Bitcoin and other similar systems, and used the blockchain technology to refer to the underlying technology portfolio. Blockchain technology is not a single technology innovation, but the portfolio of the several existing technology. It is an innovation in the sense of engineering rather than basic science. Generally speaking, blockchain has implemented some technology modules such as proof of work, certificate of rights, smart contracts, lightning network, side chain and the like, which is based on basic subjects such as cryptography, network topology, consistency algorithm and game theory.

1.3	区块链技术的核心The Core of The Blockchain Technology
我们认为，区块链技术的核心是如何达成分布式共识——即在没有中心或多个中心的网络中，各个节点如何对该网络内所发生的所有事务（transaction）达成一致认识。这些一致认识包括了事务的具体内容、有效性、时间顺序等要素。
In our view, the core of the blockchain technology is how to achieve distributed consensus, which shows how each node reaches a consensus on all the transactions happened in the network which has no center or has multiple centers. The consensus contains the specific content, the effectiveness, the time sequence of the transaction and other factors.

1.3.1	通过数字签名对事务内容、有效性达成分布式共识Reach a Consensus on the Content and Validity of the Transaction by Digital Signatures
在传统的纸质系统内，事务内容（交易指令）往往和鉴权信息（签字盖章）分别存放。比如银行窗口取款时签字确认的申请单和银行系统的取款指令总账是分开存放的。判断事务内容、有效性时需要调用外部数据，人工比对，低效且无法实现分布式共识。
In traditional paper-based system, transaction content (orders) and authentication information (signatures or stamps) are always stored respectively. For example, when you withdraw at the bank, the application form which needs to be signed and the withdrawal instruction ledger in the banking system are kept separately. Judging the content and the validity of the transaction needs to use the external data and be checked manually, which is inefficient and cannot achieve the distributed consensus.
区块链系统将事务内容和鉴权信息绑定存放。各个节点无需借助中心机构，仅凭数字签名就能自行验证交易指令的完整性（未经篡改）和有效性（签名者有权限），从而实现了对事务内容和有效性的分布式共识。
The blockchain system stores the content of the transaction with the authentication information. Without central institutions’ help, each node can verify the integrity (has not been tampered with) and the validity (signers have access right) of trading instructions with only a digital signature, which accomplish the distributed consensus on content and validity of the transaction.

1.3.2	通过共识机制对事务顺序达成分布式共识Reach a Distributed Consensus on the Sequences of the Transaction through Consensus Mechanism
由于点对点网络下存在较高的网络延迟，各个节点所观察到的事务先后顺序不可能完全一致。因此区块链系统需要设计一种机制对事务的先后顺序进行共识。这种对先后顺序达成共识的算法往往被称为“共识机制”。常见的共识机制包括：
	工作量证明：比特币、莱特币
	权益证明：点点币、NXT
	代理权益证明：比特股、Crypti、Lisk
	UNL/Quorum Slice：Ripple、Stellar
	拜占庭容错共识：小蚁区块链、Hyperledger
Due to the high network latency in the peer-to-peer network, the sequences of the transaction observed by each node cannot be the same. So it’s necessary to design a mechanism for blockchain system to reach consensus on the sequences of the transaction. The algorithm that reached a consensus about the sequences is often called the “consensus mechanism”. Common consensus mechanisms include:
	proof-of-work: Bitcoin, Litecoin
	proof-of-stake: PPcoin, NXT
	proof-of-agent’s stake: Bitshare, Crypti , Lisk
	UNL/Quorum Slice: Ripple、Stellar
	Byzantine fault-tolerant consensus: Antshares, Hyperledger

1.3.3	通过散列算法对历史数据达成分布式共识Reach a Distributed Consensus on the Historical Data through Hash Algorithm
区块链系统一般会通过引用前一区块的散列值（哈希）的方式，构造一种链式结构，实现类似于“骑缝章”的效果。任何对单笔交易内容进行的篡改都会引发绑定的数字签名的失效；任何对交易顺序进行的篡改，又会引发区块散列值的变化，导致“骑缝章”无法对上。因此，任何节点都可以无需借助于中心机构，自行验证全部的历史交易的有效性，对此达成一致认识。
Blockchain system generally construct a chain-like structures which is realized by one block reference the prior block hash, which achieves a similar effect as “across-page seal”. Any tampering with the content of single deal can make digital signature bound invalid; any tampering with transaction sequences will change block hash value and lead to a mismatching of the “across-page seal”. Therefore, any node can verify the validity of all historical transactions without the help of central authorities and reach consensus on their own.

1.3.4	对计算结果达成分布式共识Reach a Distributed Consensus on the Calculated Results
Nick Szabo在1993年提出了Smart Contract的概念，远早于区块链的出现。比特币的脚本系统是对智能合约概念的第一个基本实现。以太坊在其基础上做了较大的发展，实现了基于虚拟机技术的图灵完备的智能合约。此外，Hyperledger也实现了基于容器技术的智能合约。
Nick Szabo in 1993 proposed the concept of Smart Contract, which is far earlier than the blockchain. Bitcoin script systems was the first basic implementation of the smart contract concept. Ethereum made great progress on the basis of it, which achieved the complete Turing smart contract that based on the virtual machine technology. In addition, Hyperledger has realized the smart contract that based on the container technology.
我们认为区块链之上的智能合约是在对事务的内容、有效性、顺序、历史数据等达成共识的基础上，以这些数据作为输入，对计算得出的结果再次达成共识。
We believe that the smart contract on the blockchain is on basis of reaching a consensus on the content, validity, sequence, and historical data of the transaction, which is used as input, and reach a consensus again on the calculated results.
除了以上的各种共识的达成，区块链技术还包括了闪电网络、侧链、跨链交易、Stealth Address、Confidential Transaction等不仅仅局限于分布式共识的技术模块。
In addition to the accomplishments of all the consensus above, blockchain technology also includes some technical modules that not limited to distributed consensus, such as lightning network, side chain, chain transactions, Stealth Address, Confidential Transaction and so on.

1.4	小蚁区块链的设计目标Design Goal of The Antshares
1.4.1	合规对接实体世界Interface With the Real World
比特币、以太坊等公有链的抗审查性较好，用户可以匿名的进行转账，矿工可以匿名的进行记账。但是，抗审查性同时带来了合规上的难度。由记名的法律文件进行确权的公司股权、债权等各种资产难以合规地导入区块链。小蚁区块链的目标用户是主流互联网用户，因此设计目标上需要能够对接实体世界，合规地导入实体世界资产。为了实现这一设计目标，需要做到以下几点：
Bitcoin and ethereum with public chain have better anti-censorship, users can transfer anonymously and miners can keep accounts anonymously as well. However, anti-censorship also brings difficulties in compliance. Assets like debts and shares which registered with real name in legal documents cannot be imported in block chain with compliance. The target users of the Antshares are the mainstream Internet users, so the design objectives need to be able to interface with the real world and to import assets in real world. In order to achieve this goal, the following need to be done:

1.4.1.1	可选的身份认证Optional Authentication
实名身份信息是大量实体世界资产的确权基础。小蚁区块链中，当某笔交易需要实名时，用户需要有证明其身份的能力。同时，这种身份信息的公开范围应该由该用户控制。该笔交易外的第三方不应该获得用户身份信息。同时身份认证仅仅是一种可选项，至少不参与到需要实名的交易中去，用户无需做身份认证。
The real name identity information is the basic of clarifying right to assets in the real world. In the Antshares system, when a transaction is required to use real name, user needs to have the ability to prove his identity. Meanwhile, the scope of this kind of identity information should be controlled by the user and people outside the transaction should not obtain user’s identity information. Identity authentication is only an option, user does not need to have it if he is not involved in the transaction which require the real name.

1.4.1.1	电子凭证化，而非代币化Electronic Proof, Rather Than the Tokens
区块链资产数字化的通行做法是“代币化”。即用户发行一种自定义代币，并声明该种代币代表了某种资产的份额。然而代币化在法律上有诸多瑕疵，股权转让再法律上是一种合同，需要双方意思一致。而代币化后的股权转让则变成了一种单方同意即可完成的转账行为。因此小蚁区块链的设计目标是用电子凭证化、电子合同化的方式来导入资产。
The user issues a custom token, and declares that the tokens represent shares of some kind of assets. However, there are many legal flaws in tokens. Equity transfer is a kind of contract in law and both sides need to be consistent, yet equity transfer using tokens become a transfer with unilateral consent. So the design goal of the Antshares is to import the assets by electronic document or electronic contract.

1.4.1.2	结合人工智能认知服务Combined with AI Cognitive Service

1.4.2	最终性Final
记账的专业化Professionalization of Bookkeeping
确定性记账Bookkeeping of Certainty
我们认为现有的共识机制可以被分为两大类：“单人记账”和“联合记账”。
比特币、以太坊、比特股等均使用“单人记账”模式。以算力、权益、所获选票等作为依据，将记账权临时分配给某个节点，由这单个节点完成本次记账。在下次记账时会再次做出临时分配，以保障不会被单人垄断。
单人记账模式下，区块记账完成时，共识过程并未结束。未参与本次记账的节点会通过比较

适合用于无需身份信息的公有链。
小蚁区块链、Hyperledger 、Ripple等均使用多节点联合记账模式，即以一定的规则挑选出一些相对可信的记账节点，每次均由这些记账节点联合行使记账权。联合记账模式适合用于有身份信息的联盟链或公有链。
We believe that consensus mechanism can be divided into two categories: "nondeterministic bookkeeping" and "deterministic bookkeeping".
Bitcoin, ethereum and bitshares adopt "nondeterministic bookkeeping" mechanism, which allocate the right of bookkeeping to some node temporarily according to computing power, rights and interests, votes.

1.4.3	可扩展性与分层Extendibility and Hierarchy

1.5	小蚁区块链的应用场景：Application Scenarios of Antshares:
1.5.1	股权众筹Equity-based Crowdfunding
小蚁区块链可以被用于股权众筹。众筹完成后，初创公司可以用小蚁区块链来管理众多股东的股权，用小蚁区块链提供的去中心化交易机制进行股权交易。初创公司获得了市场估值、股权流动性，用户获得了退出机制。通过将股权登记在小蚁区块链上，初创公司能够以“区块链IPO”的方式获得资金。
The Antshares can be used to accomplish equity-based crowdfunding. After the completion of the crowdfunding, startups can use Antshares to manage the equity of shareholders and carry out transactions through decentralized trading mechanism. Startups benefit from this by getting a fair valuation and equity liquidity, the shareholders can withdraw from this easily as well. By registering the equity in Antshares, startups can collect funds in a way of 'Block Chain IPO'.

1.5.2	P2P网贷P2PLending
网贷平台使用小蚁区块链登记P2P网贷的债权后，债权变得可转让、可交易，增加了流动性，并且不仅仅局限于本平台用户。用户可以放心的购买长期债权，享受高息，而无需担心应急之需。只要通过小蚁区块链的交易转让系统，可以随时将长期债券贴现转让。
另外，企业还可以利用小蚁区块链发行自己的企业债。
P2P lending platform can register debts on Antshares, which makes the debts transferable and can be traded. It can increase liquidity and not just for users of the platform. Users can purchase the long-term debts and enjoy high interest rates without having to worry about unexpected needs. They can transfer the possession of the long-term bonds at any time by Antshares transaction system.
In addition, companies can also use Antshares to issue their own corporate bonds.

1.5.3	员工持股激励Employee Share-Motivation
采用员工持股激励制度的公司可以用小蚁区块链来进行员工持股管理。使用小蚁区块链比自建系统更经济更安全。小蚁区块链的设计给了公司灵活的股权转让控制权。公司可以限制股权仅可以被指定的员工持有，可以灵活的设置允许股权转让或交易的比例。比如可以设置为允许员工每年最多转让其本人所持股权的25%。
Companies that adopt employee share-motivation system can carry out the management of share ownership by using Antshares, which is more economical and safe than company’s self-built system. The design of Antshares makes it much more flexible for company to transfer the ownership of the share. The company can restrict the ownership of the share and specify which employee can hold the share. Furthermore, the portion of the share which is allowed to transfer or trade can be adjust easily. For example, company can restrict the portion of shares that can be transferred to be 25% at maximum for employee each year. 

1.5.4	签署电子合同Electronic Contract Signing
与比特币等基于区块链的支付系统不同，小蚁区块链是一个基于区块链的电子合同系统。用户与用户间通过私钥对合同进行签名，从而完成数字资产的转让交易。实际上，小蚁区块链可以被用于签署任意电子合同。如果合同的标的物是登记在小蚁区块链上的数字资产，那么小蚁区块链可以自动在链上进行程序化交割执行；如果合同标的物为链外的资产，那么合同参与方自行执行即可。即便是后者情况下，小蚁区块链也消除了签署、保管大量纸质合同的繁琐性，并用数字签名保证了合同的不可抵赖性。
Unlike the payment system such as bitcoin which is based on block chain, the Antshares is an electronic contract system. Users can sign the contract by their private key so as to complete the transactions of digital assets. Actually, the Antshares can be used to sign any electronic contract. If the subject matter of the contract is digital asset which is registered on the block chain of the Antshares, the Antshares can automatically execute the delivery on chain; if the subject matter of the contract is not registered on chain, then the contract parties shall execute it by themselves. Even in the latter case, the Antshares can eliminate the complexity of signing or keeping paper contracts and ensure the non-repudiation of the contract by using digital signature.

1.5.5	其他Other Case
小蚁区块链的用户发行资产功能还可以被用来发行积分点券、基金份额、财产凭证等；电子合同功能还可以被用做证据存证、金融合约等；去中心化交易所可以被用作大宗商品交易、外汇交易等。
Asset issuing feature of the Antshares can be used by users to issue bonus points, fund shares and property certificates; electronic contract feature can be used to make evidence or financial contracts; decentralized exchange feature can be used to accomplish commodities trading or foreign exchange trading and so on.

1.6	小蚁区块链的设计思想Designing of Antshares Block Chain
1.6.1	权力的去中心化 vs 事务的去中心化Decentralization of Right vs Decentralization of Transaction
财产的支配是一种权力，应当追求自治与去中心化。比特币通过公钥体系和PoW工作量证明，实现了财产权利的自治和去中心化。
然而如果按照确定性的规则，以可追究责任的方式，进行没有自由裁量度的简单事务，并不一定需要追求完全的去中心化。比如，开源程序就并不要求每个人都独立编译源代码，而是提供已编译的程序供下载，只需少数人进行编译验证即可。 
如果能够将区块链的记账系统设计成一种确定性的，没有自由裁量度的，作恶会留下密码学证据的简单事务，那么这样的记账机制就可以不追求完全的去中心化，从而获得更高的效率。
小蚁区块链中的记账人的权力远小于比特币矿工，记账仅仅是一种确定性的简单事务。通过这样的设计，小蚁区块链可以做到15秒左右的清算确认时间。
The domination of property is a kind of right, autonomy and decentralization is the goal to pursue. Bitcoin achieve the autonomy and decentralization of property right through public key system and proof-of-work mechanism. 
However, in accordance with the rules of certainty, completely decentralization isn’t necessary when completing a simple transaction in an accountable way without discretion. For example, the open source program does not require everyone to compile the source code, it provides a compiled program for download and only need few people to compile and verify it. 
If the bookkeeping mechanism of block chain can be designed as a simple transaction of certainty and without discretion, which make it possible that evil doings can be tracked by the proof of the cryptography, then pursuing the absolute decentralization will not be necessary and a higher efficiency can be acquired.
Bookkeepers in the Antshares have less power than miners in bitcoin and bookkeeping is a simple transaction with certainty. Through such design, the Antshares can confirm a transaction within 15 seconds. 

1.6.2	清算型区块链 vs 日志型区块链Liquidating Type of Blockchain vs Journaling Type of Blockchain
Ripple、Bitshares、Counterparty等区块链是一种日志型区块链，所有的用户行为都记录进了区块链。例如在基于比特币区块链的Counterparty中发送一个挂单指令，要10分钟后才能确认挂单成功（还不是成交），并且还要支付比普通转账还高的手续费。
小蚁区块链的设计理念为清算型区块链。简单地说，挂单、撤单等不产生资产变更的日志型交易不需要写进区块链。区块链仅用作登记发生资产变更的交易。清算型区块链牺牲了一部分非关键性的信息记录，但获得了更好的吞吐量、灵活性和用户体验。并且派生出了一种新型的去中心化交易模式——“超导交易”。
Ripple, Bitshares and Counterparty are journaling type of block chain, all behaviors of the user will be recorded on the block chain. For example, if an order is sent in the Counterparty which is based on block chain, this order can be confirmed by the system in 10 minutes (not executed) and user has to pay more transfer fee than they usually does.
The Antshares is designed as liquidating type of block chain. It means that instead of recording operations which will not change the assets such as sending or canceling in block chain, only those transactions that change assets will be registered. Non-critical information will be ignored in liquidating type of block chain, however, better throughput, flexibility and user experience can be acquired. Furthermore, a new type of decentralized transaction mode is invented-“Flash Trading”.

1.6.3	平行金融系统 vs 对接金融系统Parallel Financial System vs Interface Financial System
比特币的PoW机制的抗审查性极佳，用户可以匿名的进行转账，矿工可以匿名的进行记账。抗审查性同时带来了合规上的难度。比特币创造了一个独立于实体世界的平行金融系统。然而，平行金融系统难以对接实体世界资产。受实体世界法律约束的股权、债权等难以合规导入。
小蚁区块链的目标用户是整个现存互联网金融生态，需要引入大量实体世界的金融资产。因此小蚁区块链的设计充分考虑了合规要求，定位为一个对接实体世界的区块链金融系统。
PoW mechanism of bitcoin is of excellent anti-censorship, users can make transactions anonymously and miners can keep account anonymously, which brings the difficulty of compliance. Bitcoin creates a parallel financial system that is independent of the real world. However, the parallel financial system is difficult to map physical world assets. Restricted by the law of physical world, equity or debt is difficult to be introduced.
Target users of the Antshares come from internet finance eco-system, which needs to introduce a large number of financial assets from the real world. So the design of the Antshares has been fully considered the compliance requirements, the Antshares is designed as a block chain financial system which maps the real world to the block chain.
1.7	小蚁区块链的特点Features of the Antshares
1.7.1	合规对接实体金融Regulation Compliance For Interface with the Real World
与实体世界的兼容性是小蚁区块链追求的目标。
小蚁区块链为个人和公司用户都提供了中国法律认可的身份认证方案。通过身份认证的账户所参与交易的电子签名受中国《电子签名法》的认可和保护，等同于实名签章。身份认证是用户可选项，而非强制项。
Compatibility with the real world is the goal of the Antshares.
The Antshares provides the identity authentication which is legally recognized in China for individual and corporate users. The electronic signature signed by authenticated account which participates in the transaction is recognized and protected by Electronic Signature Act in China, which equals to real-name signature. The identity authentication is optional, not mandatory.
1.7.2	去中心化的“超导交易”Decentralized Flash Trading
通过一种小蚁区块链独有的去中心化交易机制“超导交易”，用户能够以超越中心化交易所的体验，完成去中心化交易。用户无需给交易所充值，就可以在交易所进行挂单。挂单成交后，交易所将成交的交易信息广播到小蚁区块链协议网络中，并被写入区块链。
A unique decentralized trading mechanism called Flash Trading provided by the Antshares can help users to complete their transaction, which go beyond the experience of trading in centralized exchange. Users can post orders in exchange instead of depositing first. After orders are post successfully, exchange will broadcast the information of executed orders in the block chain network of the Antshares and the transaction will be recorded in block chain forever.
例如某用户A通过“超导交易”卖出某公司股权，该用户无需把股权事先转入交易所。只需要在本地通过私钥对委托单进行签名，就可挂单。与对手盘成交后，对方的人民币款项将直接进入用户A的钱包，无需通过交易所中转。
For instance, user A sells his shares of some company by Flash Trading, instead of transferring shares to exchange first he can directly post orders after signing the order by his private key on his own. After the execution of the order, the money will sent to his wallet directly without transferring by exchange.
超导交易所无需管理用户的钱财，没有充值提现流程，简化了运营流程，增加了用户信任度。任何个人和机构都可以成为超导交易所，只要其运行的服务器能提供稳定的撮合服务。
Exchange using Flash Trading is not necessary to manage user’s asset and the process of deposit and withdraw can be removed, which simplifies the operation procedures and improve customers’ trust. Any individual or organization can become a Flash Trading Exchange, as long as the server they running can provide a stable matching service.
超导交易创造了一种新形态的交易——交易所负责信息的撮合，区块链负责财物的交割。由于不托管用户财物，且交易指令均有密码学证据，超导交易所没有什么特殊的权力，因此监管当局很可能不需要对超导交易所进行前置审批。我们认为随着区块链技术的主流化，超导交易这种模式会成为包括A股在内的主流金融市场的发展方向。
Flash Trading Mechanism creates a new form of trading: exchange is responsible for the matching of information, block chain is responsible for the delivery of property. Since Flash Trading Exchange has no necessity to manage user’s property and all orders have cryptographic evidence, so the regulatory authorities are likely to give up the pre-approval of the exchange. We believe that the Flash Trading Mode will be the development direction of the mainstream financial market such as A-share market along with the technology of block chain become more and more popular.
1.7.3	熟悉的用户体验：普通用户无需持有小蚁/登记券；使用查询和支付两个“密码”Similar User Experience: Possession of Antshares/Antcoins is not necessary for users; Query Password & Trade Password
小蚁区块链链上的买卖交易由“超导交易”交易所完成。用户的挂单、撤单指令本身不消耗登记券。挂单成交后，由交易所来支付写入区块链所需的登记券手续费。体验和传统股票市场一致，用户无需持有小蚁/登记券。
此外，小蚁区块链的协议设计使得小蚁区块链的客户端可以使用查询、支付两个密码（私钥）。用户体验和传统网银一致，用户学习成本低，同时提供了良好的安全性。
Orders are executed in Flash Trading Exchange. Post or cancel orders don’t consume the Antcoins. The exchange will pay the Antcoins fees that are needed for recording data in block chain after posing orders successfully. The user experience is consistent with traditional stock market and possession of Antshares/Antcoins is not necessary for users.
In addition, the protocol design of the Antshares make the system accept two passwords: query password and trade password (private key). The user experience is the same as traditional cyber banking service, which make it easy and safe for users.
1.8	法律与合规Law & Regulations
小蚁区块链中没有具备通用的支付、定价功能的原生货币，而是以网关的方式引入人民币等法币。小蚁区块链本身不是一种数字货币，而是一种区块链协议，因此没有货币方面的法律争议，不是五部委《关于防范比特币风险的通知》所指虚拟货币，可以与银行、支付机构合作。
The Antshares introduce legal tender like RMB by gateway instead of using native currencies which can be used to pay or pricing. The Antshares is not a kind of digital currency but a protocol of block chain. It is not the digital currency that specified in “Notice on the prevention of bitcoin risk” announced by 5 ministries in China, which make it possible that we can cooperate with banks or payment institutions without legal controversy of currency.
小蚁区块链上的个人和组织机构用户均可通过政府授权的CA认证机构进行实名认证。区块链上的股权登记由通过实名认证的公司进行电子签名。股权的转让和交易都由出让人、受让人、公司三方参与签名。公司参与三方签名前有义务保证股权的转让和交易符合《公司法》中“需征得原股东半数同意”、“原股东有优先认购权”、“股东人数限制”等方面的规定。小蚁区块链上的股权转让和交易的本质是一份参与各方都进行电子签名的电子合同。
Individual or organization user of the Antshares can accomplish real name authentication by CA certification institution authorized by government. The share registration in block chain is signed by company which has passed the real name authentication. The transfer or transaction of shares is signed by three parties which are assignor, assignee and the company. Company which participates in three parties signature has obligation to ensure that the transfer and transaction of the shares is compliance with the regulations in The Companies Act such as “It’s necessary to obtain the consent of the majority of the original shareholders”, ”original shareholders have preferential subscription rights”, ”Limitation of the number of shareholders” and so on. Essentially, the transfer and transaction of the shares is an electronic contract which is signed by every participators.
小蚁区块链内置了KYC（用户身份认证）和AML（反洗钱）接口方案。第三方支付、银行等金融机构可以合规的使用小蚁区块链协议。考虑到遗失密钥的可能性，小蚁区块链还设计了一种资产找回机制   ——即时你遗失了某个地址的对应私钥，你仍然可以无需借助第三方，就能找回其中的资产。
The Antshares has built-in KYC and AML interface, which make it compliant for the financial institutions such as third-party payment or banks to use. Considering the possibility of missing the private key, the Antshares design an asset-retrieving mechanism: even if you lose your private key, you can retrieve your asset without calling others for help.
2	用户系统User system
2.1	私钥、公钥、地址、账户、账户地址Private Key, Public Key, Address, Account, Account Address
私钥：一个256位的随机数，由用户保管且不对外公开。私钥是用户账户使用权以及账户内资产所有权的证明。
Private key: a 256 bit random number, which is kept by user and confidential to other people.  The private key is the proof of the usage right of the account and the ownership of the assets in the account.
公钥：每一个私钥都有一个与之相匹配的公钥。ECC公钥可由私钥通过单向、确定性的算法生成，候选方案为secp256r1（国际通用标准）、secp256k1（比特币标准）和 SM2（中国国标）。
Public key: every private key has a corresponding public key. ECC public key can be generalized by the private key through one-way and deterministic algorithm. The secp256r1 (International Standard), secp256k1 (Bitcoin Standard) and SM2 (China Standard) are alternative solutions.
地址：将一组公钥的有序排列得到的脚本，通过单向、确定性的算法生成，目前支持的脚本形式有： 
OP_M （公钥列表） OP_N OP_CHECKMULTYSIG
OP_PUSHBYTES M （公钥列表） OP_PUSHBYTES N OP_CHECKMULTYSIG
Address: a script which is generalized by a list of public keys arranged in order through one-way and deterministic algorithm. Currently supported scripts including:
地址的形式如下：
AM2Y8aSWh3LTwQBoZCNSVNCF9eqVt2vmVX（secp256r1算法对应地址）
36wgQd5KunzhDbgF7eNhm7J5paCWzY2ghj（secp256k1算法对应地址）
SSYfWvN36FsWejmGXyhBtP5iKq9EGuaEPr（SM2算法对应地址）
The format of address:
AM2Y8aSWh3LTwQBoZCNSVNCF9eqVt2vmVX（secp256r1算法对应地址）
36wgQd5KunzhDbgF7eNhm7J5paCWzY2ghj（secp256k1算法对应地址）
SSYfWvN36FsWejmGXyhBtP5iKq9EGuaEPr（SM2算法对应地址）
采用其中哪一种还是三种均支持，尚需结合数字证书和身份认证的合作方所提供方案而定。目前已确定至少支持secp256r1（国际标准）。
To choose one of them or just support all of them depends on the solution provided by digital certificate and identity certification partners. So far we have support secp256r1 (International Standard).

账户和账户地址：账户是指一定数量（1-16个）的公钥的组合。最基本的账户由一个公钥组成，其账户地址就是其1-of-1多重签名地址。更高级的设计中，账户可以由两个公钥组成，这两个公钥所生成的2-of-2多重签名的地址为账户地址。两个公钥中，数值较小的那个为支付公钥；较大的为查询公钥。持有查询公钥对应的私钥（即查询私钥）可以读取该账户所能控制的资产的余额和历史交易信息，持有查询私钥和支付私钥可以支配该账户所能控制的资产。结合小蚁区块链的隐私地址方案，用户可以对外提供一个固定的账户地址作为收款信息，而不会牺牲隐私。
Account and Account Address: account is a combination of some (1-16) public keys. The primary account is composed of one public key and its corresponding account address is the 1-of-1 multi-signature. In a more sophisticated design, the account can be composed of two public keys and its corresponding account address is the 2-of-2 multi-signature address generated by public keys. Of two public keys, the smaller one is for trade and the larger one is for query. User who holds the query private key can check the balance and transaction history of the account, and user who holds both the query private key and the trade private key can dominate the asset of the account. Combined with the privacy address mechanism of the Antshares, user can provide a fixed account address as his collection information, without sacrificing privacy.
在钱包客户端设计中查询私钥和支付私钥可以分别用查询密码和支付密码加密。用户的体验和使用网银相同，用查询密码登陆，用支付密码支付。
In the design of wallet client, the query private key and the trade private key can be encrypted by query password and trade password respectively. In addition, the protocol design of the Antshares make the system accept two passwords: query password and trade password (private key). The user experience is the same as traditional cyber banking service: query password for login and trade password for trading.
2.2	身份认证The Identity Authentication
用户（个人或机构）可以向CA申请身份认证，以便于在交易中向对方提供身份信息。申请认证时，用户向CA提供本人所控制的公钥和身份证明材料，并以对应私钥签名。核实无误后，CA向用户颁发一份数字证书，该证书由CA机构签名，证书内包含了用户的公钥和身份信息。该数字证书证明了该公钥和用户身份间的一一对应关系。（见图1）
User (individual or organization) can apply to CA for identity authentication in order to provide another party in transaction with identity information. When applying for certification, user will provide the public key and the identity certificate to the CA, which are signed by the corresponding private key.
After verification, CA issued a digital certificate signed by the CA institution to the user, which contains the user's public key and identity information. The digital certificate proves the one-to-one correspondences between the public key and the identity of the user. (See Figure 1)
用户在使用小蚁区块链时，以此公钥对应的私钥对交易进行签名。该签名符合中国《电子签名法》中“可靠电子签名”的定义，具备法律效力。（见图2）
User can sign the transaction by private key when using the Antshares. This signature is consistent with the definition of "reliable electronic signature" in Electronic Signature Act of China and has the legal effect. (See Figure 2)

 
包含用户身份信息的数字证书由用户自行保存，不存储在小蚁区块链上。因此，除非用户主动向他人提供数字证书，任何第三方均无法获知其身份信息。除非主动提供，用户的身份和其公钥之间没有对应关系。
The digital certificate containing the user identity information is kept by the user, instead of storing in the block chain of the Antshares. Therefore, any third party cannot get the identity information unless the user provides a digital certificate to others actively. There is no correspondence between the user's identity and its public key unless telling people so.
2.3	隐私保护——公开地址 vs 隐私地址Privacy Protection: Public Address vs Private Address
数据公开和隐私保护看似矛盾，小蚁区块链使用基于多重签名的Stealth Address隐私地址方案很好的解决了此问题。使用隐私地址后，除了该笔交易的直接参与者，其他人都无法知晓该笔交易的参与者身份。
Data disclosure and privacy protection seems to be contradictory, the Antshares adopt Address Stealth mechanism which is based on multi-signatures is a good solution to this problem. After using private address, other people are unable to know the identity of the participants of the transaction except for the direct participants in the transaction.
隐私地址下的交易数据仍然是全部公开的，但每笔交易间不存在可分析的联系性。即使是同一人向你发送了多笔交易，这些交易也会分散在多个毫无联系的地址中，除了你本人没有人能发现或证明这若干个地址属于你。
Transaction data is still open in the private address, however, there is no analyzable relationship between each transaction. Even if it is the same person who sent you a number of transactions, these transactions will be scattered in a number of unrelated addresses, one can find or prove that this number of addresses belong to you except yourself.

比特币的Stealth Address方案为BIP63提案。小蚁区块链在此基础上进行了扩展，加入了多重签名和查询私钥的特性，形成了自己的隐私地址方案，具体将另文详细详述。
Bitcoin Address Stealth scheme is the BIP63 proposal. On the basis of this scheme, the Antshares add features like the multi-signature and the query private key to build its own private address scheme, specific details will be explained in other articles.

3	资产Asset
小蚁区块链内的资产可以分为原生资产和用户发行资产。原生资产是小蚁区块链协议内部权益的载体，用户发行资产是代表小蚁区块链协议外的资产或权益的载体。
The Antshares has two kinds of assets which are primary assets and the user issued assets. The primary asset is the carrier of the internal interest of the Antshares, and the user issued assets represent the carrier of the external interest of the Antshares.
3.1	原生资产Primary Asset
小蚁区块链内置两种原生资产：小蚁和登记券。
The Antshares have two kinds of primary asset: the Antshares and the Antcoins.
3.1.1	小蚁 AntShare，缩写为ANS The Antshares, ANS
小蚁共1亿份，代表了小蚁区块链协议的所有权。在创世块中1亿份小蚁被创设，随后按一定分配方案进行分配。小蚁总量上限不可增加。
小蚁的主要权益为：
a)	投票产生记账人
b)	持续获得登记券作为系统分红
c)	投票决定小蚁区块链协议的重大事项

The Antshares have 100 million which are created in Genesis Block and will be allocated according to schedule, which represent the ownership of the Antshares. The total amount of the Antshares cannot be increased.
The principle interests of the Antshares:
a) Voting for validators;
b) Obtain the Antcoins as bonus of the system;
c) Voting to decide the major issues in the Antshares;
3.1.2	登记券 AntCoin，缩写为ANC The Antcoin, ANC
登记券总量为1亿，可精确到10-8，代表小蚁区块链协议的使用权。登记券按照一定分发曲线在每个区块中持续分配给小蚁的持有者。登记券总量上限不可增加。
登记券的分配算法如下：
当前区块的发行数量 = （总量 – 上个块的已发行量）x 2.4297257e-7 
登记券的主要用途为：
a)	支付小蚁区块链的附加服务费
b)	支付小蚁区块链的基本字节费
c)	作为记账候选人押金
The Antcoins have 100 million with precision of 10-8, which represent the usage rights of the Antshares and will be allocated according to the distribution curve to holders of the Antshares. The total amount of the Antcoins cannot be increased.
The distribution algorithm of the Antcoins:
Issued amount of current block = （Total amount – issued amount of previous block）x 2.4297257e-7
The Antcoin is mainly used for:
a) Paying the service fees of the Antshares;
b) Paying the byte fees of the Antshares;
c) Deposit for validator candidate.
3.2	用户发行资产Issuing Asset
任意用户均可发行资产。资产经过创设、分配两个步骤生成。
Any user can issue assets. The assets can be generalized by two steps which are creation and allocation.
3.2.1	货币Currency
小蚁区块链协议以网关的形式引入外部货币。货币的转账无需接收方签名。
The Antshares introduce legal tender by gateway. The transfer of currency is unnecessary for recipient to sign.
3.2.2	股权类资产Equity-like Asset
股权类资产用作代表有限公司股权（或股份公司股票）的用户发行资产。股权类资产的转让或交易需要接收方签名同意。
Equity-like asset can be used for joint-stock company to issue their shares as asset. The transfer of equity-like asset is necessary for recipient to agree and sign.
3.2.3	债权类资产  Debt-like Asset  
债权类资产用作代表个人或组织机构的货币性债务。
Debt-like asset can be used as monetary debt of individual or organization.
3.2.4	其它资产Other Asset
其它类型资产，资产创始人可进行自定义。
Other type of asset which can be defined by creator of the asset.
4	交易类型Transaction Type
交易是指小蚁区块链协议中引起资产的权益或小蚁区块链协议的权益发生变化的事务。小蚁区块链系统内设计了多种类型的交易，每一笔交易都包含输入列表、输出列表、签名列表，以及与交易类型相关的特定数据。
Transaction is a kind of transaction that causes the rights and interests change of the assets issued in the block chain or the change of rights and interests of the Antshares. Various types of transactions are designed in the Antshares and each transaction includes the input list, the output list, the signature list, and the specific data related to the transaction type.
4.1	资产相关交易Transactions of Assets
4.1.1	资产创设Asset Creation
用作创设一种新的用户发行资产。用户可以自己定义资产的类型、名称、总量等，并指定资产的管理员账户。创设资产需要消耗一定数量的登记券作为附加服务费。
This kind of transaction is designed to create new assets issued by users. User can define the type, name and total amount of the asset, and designate the asset manager account. The creation of the asset will consume a certain amount of the Antcoins as additional service fee.
4.1.2	资产分配Asset Allocation
在资产创设所设定的总量上限范围内，进行从无到有的分配，在任意发行人指定的地址中生成该资产。资产分配可以一次性完成，也可以在任意时间内分批完成。
Within the upper limit of the assets, this transaction will generalize and allocate the assets to addresses specified by issuer. Allocation of the assets can be completed at one time or in several times at any time.
4.1.3	资产变更、注销、冻结Change, Write Off, Freeze Asset
尚不支持，将在未来版本中支持。
Not available yet. It will be supported in future releases.
4.2	转移、交换资产相关交易Transfer or Exchange Asset Transactions
4.2.1	合同交易Contract Transaction
指定所有参与方的交易，并可以根据参与交易的资产类型判断是否要求对方确认接受。对手方可以选择确认接受（签名）或拒绝（忽略）。
Transaction that user can specify participating parties and determine whether it’s required that the counterparty need to confirm the acceptance of the transaction according to the type of assets in the transaction. The counterparty can choose to accept (sign) or refuse (ignore) the deal.
4.2.2	委托交易Agent Transaction
不指定对手方，但指定一个代理人的合同，由代理人负责撮合交易的对手方。“超导交易”即通过委托交易这种交易类型来实现。超导交易的委单数据结构如下：
This transaction specifies an agent’s contract instead of designating counterparty. This agent is in charge of matching the counterparties of the transaction. Flash Trade is accomplished in this kind of transaction. The order of Flash Trade is like this:
public class Order //委托单
{
    public UInt256 AssetId; //交易物
    public UInt256 ValueAssetId; //价格单位
    public UInt160 Agent; //代理人
    public Fixed8 Amount; //交易总量
    public Fixed8 Price; //交易价格
    public UInt160 Client; //委托人
    public TransactionInput[] Inputs; //交易输入
    public byte[][] Scripts; //签名列表
}
4.3	记账相关交易Bookkeeping-related Transactions
4.3.1	登记、撤回候选记账人Registeration & Withdrawal of Candidate Bookkeepers
希望登记为候选记账人的用户，需支付一笔附加服务费，并同时冻结一笔登记券在记账人地址上。候选记账人可以随时动用被冻结的登记券，但如果这么做了，就会丧失记账人资格，需要重新登记成为候选记账人。
用户应在登记成为候选记账人之前就做好参与记账的技术准备。候选记账人随时可能被选为正式记账人。
User who wants to register as a candidate for the bookkeeper needs to pay an additional service fee, and at the same time a certain amount of the Antcoins will be frozen in bookkeeper’s address. Bookkeeper can use the frozen Antcoins at any time, however, if he does that he will lose the qualification of the bookkeeper and needs to register as a candidate all over again.
The user shall be prepared to participate in the bookkeeping before registration as a candidate. A candidate can be elected as a formal bookkeeper at any time.
4.3.2	选举记账人Election of Bookkeepers
详见记账机制
Details explained in Bookkeeping Mechanism.
4.4	交易费用Transaction Fee
交易费用分为基本字节费和附加服务费，均以登记券支付。其中，附加服务费会被销毁，成为未分配的部分，参与未来分配；基本字节费则被支付给记账人作为记账奖励。
Transaction fee will be paid with the Antcoins, including basic byte fee and additional service fee. The additional fee will be destroyed and be part of the unallocated antcoins, which are allocated in future. The basic byte fee will be paid to bookkeeper as reward.
4.4.1	基本字节费The Basic Byte Fee
基本字节费是因交易占用传输带宽和区块链字节所产生的费用。基本字节费和交易的字节数正相关，由记账人收取。记账人可自行决定是否收取以及费率标准。
The basic byte fee is the cost of the transaction which occupies the transmission bandwidth and the bytes of block chain. The basic byte fee is positively related to the number of bytes in the transaction and charged by bookkeepers who can decide whether or not to charge and what the rate standard is.
4.4.2	附加服务费The Additional Service Fee
附加服务费是使用小蚁区块链协议完成某些高级功能而需支付的费用。目前需要支付附加服务费的交易类型为：资产创设、资产变更、资产注销、资产冻结 、候选记账人登记。
附加服务费不由任何人收取，而是立即销毁，恢复到未分配的状态，进而最终通过前述登记券分配机制，按持股比例再分配给小蚁的持有人。
The additional service fee is the cost of the advanced features of the Antshares. At present, the types of transactions that need to pay the additional service fee are: asset creation, asset change, asset write-offs, asset freeze, and candidate bookkeeper registration.
The additional service fee will not be collected by anyone, but destroyed immediately and restored to the state of the unallocation. Eventually it will be allocated to holders of the Antshares according to the proportion of the shares by the Antcoins allocation mechanism.
5	记账机制Bookkeeping Mechanism
5.1	区块链Block Chain
小蚁区块链使用类似比特币的区块链来记录数据。
区块链可以被想象成一本账本，每个区块就是这个账本里的一页账目。每页账目里包含了一个预设时间段里的所有交易。
小蚁区块链的区块链约每15秒生成一个区块。新区块附加于前一个区块之后，形成一个链的结构。每个区块内包含了15秒内所发生的交易信息，以及其他必要的检索和校验信息。
The Antshares use the block chain to record data like bitcoin.
Block chain can be thought of as a book of accounts, each block is like a page of the books. Each account contains transactions in a period of time.
A new block will be created in 15 seconds. New block is attached to the previous block and form a chain structure. Each block contains 15 seconds of transactions, as well as other necessary retrieval and validation information.
小蚁区块链的区块数据结构如下图示：
The data structure of the block:
public class Block //区块
{
    public uint Version; //版本
    public UInt256 PrevBlock; //链接的区块
    public UInt256 MerkleRoot; //交易列表的散列值
    public uint Timestamp; //时间戳
    public uint Bits; //保留字段
    public ulong Nonce; //随机数
    public UInt160 NextMiner; //下一个区块的记账人
    public byte[] Script; //签名
    public Transaction[] Transactions; //交易列表
}
  

一个完整的区块链包含了自创世块以来的所有交易信息，依次执行这些交易就能得到当前的所有资产的归属和状态。
区块链技术的去中心化特点保障了系统的健壮性和安全性；公开数据特点保证了系统的透明性和可审计性；小蚁区块链可以以极低的成本完成传统中心化数据库的等量事务。
A complete block chain contains all of the transaction information that has been created since the genesis block. The current ownership and status of all the assets can be obtained by executing these transactions.
The decentralization feature of the blockchain technology guarantee the robustness and security of the system; Data openness guarantee the transparency and auditability of the system. The Antshares can complete the equivalent amount of transactions at very low cost, which compares with traditional centralized database.
5.2	共识机制——中性记账Consensus-Neutral Bookkeeping
共识机制是指运行小蚁区块链协议的各节点对当前区块链状态达成一致意见的机制。
小蚁区块链通过小蚁持有人投票选举，来决定记账人及其数量；被选出的记账人进行对每个区块内容进行共识，来决定其中所应包含的交易。
Consensus is the mechanism that each node of the block chain reach an agreement to current chain status.
The Antshares decide who is the bookkeeper and the number of the bookkeepers by the Antshares holders’ voting. The bookkeepers elected will carry out a consensus on each block and determine which should be included in the transaction.
5.2.1	中性记账的特点Feature of the Neutral Bookkeeping
小蚁区块链的记账机制被称为“中性记账“。
PoW/PoS/DPoS的出发点是解决“谁有记账权”这一问题。而中性记账则主要解决“如何限制记账人权力“这一问题。在中性记账的共识机制下，记账人只有选择是否参与记账的权力，而不能改变交易数据，不能人为排除某笔交易，不能人为对交易进行排序。
The bookkeeping mechanism of the Antshares is called neutral bookkeeping.
The main aim of PoW/PoS/DPoS is to solve the problem that who has the right to keep accounts. The neutral bookkeeping is mainly to solve the problem that how to limit the power of the bookkeepers. In the consensus mechanism of neutral accounting, the bookkeeper only has the right to participate in the bookkeeping, and cannot change the transaction data, cannot remove a transaction, cannot change the order of the transactions.
小蚁区块链的中性记账区块链可以做到：
a)	15秒一个区块，优化后有望达到5秒以内
b)	单个记账人不能拒绝包含某笔交易进入当前区块
c)	每个确认由全体记账人参与，一个确认就是完全确认
d)	结合“超导交易”机制，记账人不能通过构造交易来抢先成交牟利（front-running）
The Antshares that using neutral bookkeeping mechanism can:
a)	A block can be created in 15 seconds, which can be improved to 5 seconds. 
b)	Single bookkeeper cannot refuse to have a transaction included into the current block.
c)	Each confirmation is participated by all bookkeepers. One confirmation is fully confirmation.
d)	Combined with Flash Trade, the bookkeeper cannot construct a front-running transaction to make profits.
5.2.2	选举记账人Election of The Bookkeeper
小蚁的持有人可以发起“选举记账人”交易，对选择任意数量个（1-1024个）候选记账人进行投票支持。我们认为记账人应当实名化，候选记账人应当通过其他信道（如参选网站）提供能证明其真实身份的数字证书。
The holders of the Antshares can initiate the election transaction and make their own choice on any number of (1-1024) candidates by voting for the bookkeeper. We believe that the bookkeeper should be real name, the candidate should provide digital certificate which can prove his true identity through other channels (such as website).
小蚁区块链协议实时统计所有投票，并计算出当前所需记账人的人数和记账人名单。所需记账人人数算法为：将所有选票按所支持人数排序，按所持小蚁的权重取中间的50%，然后取算术平均值。当人数不足最低标准时，将启用系统预置的后备记账人来顶替。
The Antshares implement real-time statistics to all voting and calculate the number of the bookkeepers that are required then provide with the list of bookkeepers. The number of bookkeepers required is calculated by this rule: we have the bookkeepers list sorted by the number of supporters, take the middle of the 50% according to the weight of the Antshares, and then take the arithmetic mean.
所需记账人人数确定后，按由高到低的得票数确定记账人名单。
1份小蚁投给一个候选记账人，计1票；1份小蚁投给多个候选记账人，各个候选记账人各计得1票。
After determination of the number of bookkeepers, make the bookkeeper list sorted by votes from high to low. 
One ant share to vote for one candidate, one vote counted; one ant share to vote for a number of candidates, each candidate get one vote.
5.2.3	对区块随机数达成共识Consensus on Block Random Number
每个区块生成前，记账人之间需要协作生成一个区块随机数。小蚁区块链使用Shamir’s Secret Sharing Scheme（简称“SSSS方案”）来协作生成随机数。
SSSS方案通常用于密码共享。通过SSSS方案，可以通过密文S生成N份密文碎片，持有其中的K份，就能还原出密文S。
The bookkeepers are required to collaborate to generate a block random number before the generation of each block. The Antshares adopt Shamir’s Secret Sharing Scheme（called“SSSS scheme” for short）to collaborate to generate random number.
小蚁区块链记账人（假设为N+1个）之间通过3步可以对随机数达成共识。
第一步，自选一个随机数，将此随机数通过SSSS方案生成N份碎片，用其他N个记账人的公钥加密，并广播。
第二部，收到其他N个记账人的第一步的广播后，将其中自己可解密的部分解密，并广播。
第三步，收集到至少K份密文碎片后，解密出随机数；获得所有记账人的随机数后，合并生成区块随机数。
The bookkeepers (assuming N+1) of the Antshares can reach a consensus with 3 steps:
Step1: Choose a random number which will be fragmented into N pieces according to SSSS scheme. These N pieces will be encrypted by N bookkeepers and then broadcasted.
Step2: After receiving the broadcast from N bookkeepers in first step, decrypt those can be decrypted by his own and then broadcast.
Step3: After collecting at least K copies of the encrypted fragments which can be decrypted to be random number. Acquiring random number from all bookkeepers, then combine these numbers and generate block random number.
区块随机数由各个记账人协同生成，只要有一个诚实的记账人参与其中，那么即便其他所有记账人合谋，也无法预测或构造此随机数。
Block random number is generated collaboratively by bookkeepers. As long as there is an honest bookkeeper, even if all other bookkeepers commit conspiracy, the random number cannot be also cannot be predict or constructed.
5.2.4	对区块所包含的交易达成共识Consensus on the Transactions Contained in Block
在上述区块随机数生成的第一步的广播中，记账人还同时广播其认为应该写入本区块的每笔交易的散列值。其他记账人侦听到广播后，检查自己是否有该交易散列值的对应交易数据，如没有则向其他节点请求。
At the first step of the generation of random numbers in block, the bookkeepers also broadcast the hash value of each transaction which should be written into the block. When other bookkeepers receive the broadcast, they will check if they have the corresponding transaction data of the hash value, if not, they will send requests to other nodes.
当区块随机数产生后，每个记账人合并所有第一步广播中的交易（剔除只有散列值但无法获得交易数据的交易），并签名。获得2/3记账人的签名，则本区块完成；否则，本区块的本轮共识失败，退回5.2.3的第一步再次尝试进行共识。
After the block random number has been generated, every bookkeeper combine all transactions (except transactions that only have hash value but the transaction data cannot be acquired) and sign them. When 2/3 bookkeepers’ signatures are acquired, the consensus of this block is reached. Otherwise, the consensus of this block fails and rollback to 5.2.3 to try to reach a consensus all over again.
5.2.5	对登记券分配达成共识Consensus on Allocation of The Antcoins
每个区块中除了用户发起的交易外还有一笔特殊的交易用于将登记券分配给小蚁的持有人。其算法是根据区块随机数，以持股量为权重，随机发送给小蚁持股人。每个区块里分配的登记券数量详见3.1.2所述算法。
Besides the transactions made by user, there is another special transaction which is used to allocate the Antcoins to users. The algorithm is: according to the weight of the shares and the random number, the Antcoins are randomly sent to the shareholders of the Antshares. The number of the Antcoins allocated each block is calculated by the algorithm in 3.1.2.
6	分配机制Allocation Mechanism
6.1	小蚁分配方案Allocation Mechanism of The Antshares
用户通过参与众筹、交易所购买、场外转让等方式获得小蚁。小蚁代表了小蚁区块链协议这个网络的所有权。
Users can participate in the crowdfunding, purchase in exchange, transfer in OTC market and other ways to get the Antshares. The Antshares represent the ownership of the block chain network.
6.2	登记券分配机制Allocation Mechanism of The Antcoins
创世块中，无人持有登记券。随后根据一定算法，每个块向小蚁的持有者按比例概率分配登记券。具体的分配机制详见3.1.2所述。
In genesis block, no one holds the Antcoins. Each block will allocate the Antcoins to holders of the Antshares according to proportion and probability calculated by algorithms. Details of the allocation mechanism is described in 3.1.2.
7	周边生态Eco-system
7.1	交易所Exchange
小蚁和登记券可以在例如火币、OKCoin、比特币中国、比特时代这样的中心化交易所交易，也可以在小蚁区块链的区块链上以超导交易的形式交易。
目前交易所的大量成本耗费在资产和货币的充值提现上。超导交易所不需要参与资产的交割，大大减轻了运营成本。详见前文1.3.2“超导交易“。
The Antshares and the Antcoins can be traded in centralized exchange such as huobi, OKCoin, BTCC and btc38. In addition, they also can be traded in the block chain of the Antshares in a way of Flash Trade. 
At present, a large percent of cost is spent on the deposit and withdrawal for exchanges. It’s not necessary for Flash Trade Exchange to participate in the delivery of assets, which reduce the operating costs greatly. Details are explained in 1.3.2.
7.2	钱包Wallet
钱包服务商可以通过默认设置，来鼓励小蚁的持有人选举钱包服务商成为记账人。记账人可以获得登记券（基本字节费）作为经济回报。为钱包服务商运营好钱包服务提供了额外的经济激励。
Wallet service providers can encourage holders of the Antshares to elect themselves as the bookkeepers by default settings. The bookkeeper can get the Antcoins (basic byte fee) as reward, which inspires wallet service providers to provide better service.
7.3	众筹、P2P网贷Crowd-Funding，P2P Lending
中国的股权众筹监管意见已明确不允许众筹平台自营股权交易系统。众筹平台可以使用小蚁区块链作为其平台众筹项目的股权管理系统，即满足了用户的转让、交易需求，也合乎监管规定。
同理，网贷平台也可以使用小蚁区块链作为其平台网贷项目的债权管理系统。
Suggestions on equity-based crowdfunding given by regulatory institution explicitly forbid crowdfunding platforms to operate equity trading system by their own. Crowdfunding platforms can use the Antshares as their equity management system, which can satisfy regulatory requirements and customers’ demand such as transfer or trade.
8	总结Conclusion
小蚁区块链使用了区块链技术来完成了资产的注册登记、转让交易、清算交割。通过将资产数字化，使得任意实体资产的财产权益变成可编程化。通过区块链技术的原子级交易和实时交割特性，极大缩减了证券交易的营运成本和生态链条。我们相信小蚁区块链不仅相对于传统金融系统具有压倒性的优势，还将创造出全新的数字化金融生态。
The Antshares uses block chain technology to complete the registration, transfer, settlement and delivery of the assets. By digitizing the assets, the property rights of any entity assets can be programed. With features of the block chain technology like transaction in atomic level and real-time delivery, the operating costs can be greatly reduced and the ecochain of the can be optimized in security market. We believe that the Antshares have an overwhelming advantage compared with the traditional financial system and will create a new digital financial ecosystem.
