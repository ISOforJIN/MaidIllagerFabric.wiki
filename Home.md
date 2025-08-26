# MaidIllagerFabric wiki
![2023-06-02_22 08 54](https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/assets/17330907/7a761c59-a6c2-4040-96ab-6f2f05f2b528)
このページはMinecraft Fabric用のMod "MaidIllagerFabric" のwikiです。

# MaidIllager とは
邪悪な村人の見た目が若干変わるModです。  
これはFabric版です。[Forge版はこちら](https://github.com/Yokohama-Miyazawa/MaidIllagerForge/wiki)

[LittleMaidModelLoader-Architectury](https://github.com/SistrScarlet/LittleMaidModelLoader-Architectury)のテクスチャ画像を改変の上使用しています。    
あみたろの声素材工房様( https://amitaro.net/ )の音声を使用しています。

# 対応バージョン
- Minecraft Fabric 1.21-1.21.1
- Minecraft Fabric 1.20-1.20.6
- Minecraft Fabric 1.19

# 注意
- このModは開発中です。導入は自己責任でお願いします。
- 営利目的での利用は禁止です。

# ダウンロード
リンク先にある`.jar`ファイルをダウンロードして、`mods`フォルダに入れてください。
|リンク|対応バージョン|
|---|---|
|[0.1-fabric-1.21.2](https://github.com/ISOforJIN/MaidIllagerFabric/releases/tag/v0.1-fabric-1.21.2)|1.21.2, 1.21.3, 1.21.4, 1.21.5|
|[0.1-fabric-1.21.x](https://github.com/ISOforJIN/MaidIllagerFabric/releases/tag/v0.1-fabric-1.21.x)|1.21, 1.21.1|
|[0.2.2-fabric-1.20.x](https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/releases/tag/v0.2.2-fabric-1.20.x)|1.20, 1.20.1, 1.20.2, 1.20.3, 1.20.4, 1.20.5, 1.20.6|
|[0.3-fabric-1.19](https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/releases/tag/v0.3-fabric-1.19)|1.19|

[以前のバージョンはこちら](https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/releases)

# テクスチャ切替機能
2種類のテクスチャがあり、切り替えられます。  
左: 変更前, 右: 変更後   
<div>
<img src="https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/assets/17330907/755dc9fe-b8bc-44c7-b0b0-54f3d4ef210b" width="48%" alt="2023-12-14_22 19 29"/>
<img src="https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/assets/17330907/984cab1a-4b45-4d6f-8cd3-9d0cce2af0d5" width="48%" alt="2023-12-14_22 23 13"/>
</div>

切り替える方法は以下の2種類です。

## 1. GUIで切り替える(1.20.x用および1.21.x用のみ。前提Modあり)
- [Mod Menu](https://modrinth.com/mod/modmenu)
- [Cloth Config API](https://modrinth.com/mod/cloth-config)
を入れることで、Mod一覧画面から切り替えることができます。  
<img width="95%" alt="2024-01-12 18 39 25" src="https://github.com/Yokohama-Miyazawa/MaidIllagerFabric/assets/17330907/5ecd19c2-5b32-46ba-9469-ea4b81d47eb9">

## 2. propertiesファイルを直接書き換える(前提Modなし)  
`config`フォルダ(`mods`フォルダと同じ階層にあります)の`maidillagerconfig.properties`ファイルにある`umuLike`の値を`false`から`true`に書き換えます。  
