## Welcome to the installROSTX2 wiki!  

# installROSTX2 NVIDIA Jetson   

* TX2にロボットオペレーティングシステム（ROS）をインストールする  

これらのスクリプトは、NVIDIA Jetson TX2開発キットにRobot Operating System（ROS）をインストールします。  

L4T 28.2（JetPack 3.2）  

以前のバージョンのリリースまたはタグを参照してください。  

このスクリプトはROS KineticのUbuntu ARMインストールに基づいています：  
```
　　http://wiki.ros.org/kinetic/Installation/Ubuntu
```
ROSのARMビルドのメンテナは:
```
　　http://answers.ros.org/users/1034/ahendrix/
```
2つのスクリプトがあります。

### installROS.sh

Usage:
```
 ./installROS.sh  [[-p package] | [-h]]
 -p | --package <packagename>  ROS package to install
                               Multiple Usage allowed
                               The first package should be a base package. One of the following:
                                 ros-kinetic-ros-base
                                 ros-kinetic-desktop
                                 ros-kinetic-desktop-full
```
パッケージが指定されていない場合、デフォルトはros-kinetic-ros-baseです。

使用例：
```
$ ./installROS.sh -p ros-kinetic-desktop -p ros-kinetic-rgbd-launch
```

このスクリプトは、ベースラインのROS環境をインストールします。  

いくつかのタスクがあります：
```
Enable repositories universe, multiverse, and restricted
Adds the ROS sources list
Sets the needed keys
Loads specified ROS packages, defaults to ros-kinetic-base-ros if none specified
Initializes rosdep
```
```
　　リポジトリをユニバース、マルチワールド、および制限付きで有効にする
　　ROSソースリストを追加する
　　必要なキーを設定します。
　　指定されたROSパッケージをロードします。指定されていない場合、デフォルトはros-kinetic-base-rosになります
　　rosdepを初期化する
```

このファイルを編集して、アプリケーション用のROSパッケージを追加することができます。

### setupCatkinWorkspace.sh　
使用法：
```
$ ./setupCatkinWorkspace.sh [optionalWorkspaceName]
```

ここで、optionalWorkspaceNameは、使用するワークスペースの名前です。  
デフォルトのワークスペース名はcatkin_wsです。  
このスクリプトは、いくつかのROS環境変数も設定します。  
詳細については、スクリプトを参照してください。

## リリースノート  
2018年4月  
* L4T 28.2  
2017年11月  
* L4T 28.1  
2017年3月 初回リリース  
* L4T 27.1  

ライセンス  
* MITライセンス  

著作権（c）2017-2018 Jetsonhacks

本ソフトウェアおよび関連するドキュメンテーションファイル（以下「本ソフトウェア」といいます）のコピーを取得した者は、本ソフトウェアを制限なく使用、複製、改変、マージする権利を含むがこれに限定されるものではなく、本ソフトウェアのコピーを発行、配布、サブライセンス許諾、および/または販売すること、および本ソフトウェアが提供されている人に、以下の条件に従うことを許可すること。

上記の著作権表示およびこの許可通知は、本ソフトウェアのすべてのコピーまたは実質的な部分に含まれるものとします。

本ソフトウェアは、商品性、特定の目的への適合性および非侵害性の保証を含むが、明示的または黙示的ないかなる保証もなく、現状のまま提供されます。  
作者または著作権者は、いかなる場合も、本ソフトウェアまたはその使用に関連して発生したものであっても、その使用に起因するものであっても、契約違反、その他の損害賠償その他の損害賠償の責任は負わないものとします。