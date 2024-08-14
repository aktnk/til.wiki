## 前提条件

* Kubernetes v1.31
* bash

## 設定手順

* `.bashrc` に `kubectl completion bash` の実行結果を追加する

  ```
  $ source <(kubectl completion bash)
  $ echo "source <(kubectl completion bash)" >> ~/.bashrc
  ```