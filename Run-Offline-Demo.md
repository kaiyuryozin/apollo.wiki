# Run Offline Demo

必要なハードウェアがない場合、Apolloはシミュレーションを実行する方法を提供します。

[ Build and Release](https://github.com/ApolloAuto/apollo/blob/master/docs/howto/how_to_build_and_release.md)ページの[docker install](https://github.com/ApolloAuto/apollo/blob/master/docs/howto/how_to_build_and_release.md#docker)セクションの手順に従って、ドッカーリリース環境を設定します。

セットアップ手順：

1. 次のコマンドを使用して、ドッカーのリリース環境を開始します。
```
bash docker/scripts/dev_start.sh
```
2. ドッカーのリリース環境に入る：
```
bash docker/scripts/dev_into.sh
```

3. コンテナ内にApolloを構築する：
```
bash apollo.sh build
```

注：GPUをお持ちでない場合は、代わりに次のスクリプトを使用できます
```
bash apollo.sh build_cpu
```
4. ros呼び出しを開始し、モニターモジュールとDreamviewを起動するためのブートストラップ

```
bash docker/scripts/dev_into.sh
```
5. 今あなたはローズバックをプレイすることができます：
```
sudo python docs/demo_guide/rosbag_helper.py demo_2.0.bag #download rosbag
rosbag play demo_2.0.bag --loop
```
--loopオプションを使用すると、rosbagはループ再生モードでバッグを再生し続けることができます。

6. Chromeを開いてlocalhost：8888にアクセスして、Apollo Dreamviewにアクセスして、下の画面を開きます。
![](https://github.com/ApolloAuto/apollo/raw/master/docs/demo_guide/images/dv_trajectory.png)