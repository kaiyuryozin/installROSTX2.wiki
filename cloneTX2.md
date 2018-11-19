クローンTX2
TX2とフラッシュをクローンするには：

電源を抜いてからTX2をリカバリーモードに設定し、電源を入れ、電源ボタンを押してから強制回復ボタンを押したままリセットボタンを押し、5秒後に強制回復ボタンを放します。

L4T_install_dir / 64_TX2 / Linux_for_Tegraにある次のコマンドを使用して、goldboardファイルシステムパーティションからsystem.imgを読み込みます。

sudo ./flash.sh -r -k APP -G clone.img jetson-tx2 mmcblk0p1

これにより、ディレクトリにclone.imgとclone.img.rawが作成されます。

次のコマンドを使用して、clone.img.rawを/bootloader/system.imgディレクトリにコピーします。
sudo cp clone.img.raw bootloader / system.img

ボードがすでにデフォルトのリリースイメージでフラッシュされている場合は、次のコマンドを使用して、クローンイメージをAPPパーティションにフラッシュします。
sudo ./flash.sh -r -k APP jetson-tx2 mmcblk0p1

ボードがデフォルトのリリースイメージでフラッシュされていない場合は、次のコマンドを使用します。
sudo ./flash.sh -r jetson-tx2 mmcblk0p1
