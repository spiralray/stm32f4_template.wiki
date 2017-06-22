`src/main.cppp`及び`makefile`はSTM32F4Discoveryボード用にデフォルトでは設定されています。

以下ではSTM32F4Discovery用のLチカサンプルコードをボードに書き込むまでの例を示します。

# プロジェクトのビルド
```
cd ~/workspace/stm32f4_template
make
```

# ターゲットへの書き込み
コンピュータにDiscoveryボード(又はST-LINK)を接続し、以下コマンドを実行
```
make flash
```

Discoveryボード上のLED4つが点滅していれば書き込み成功です。