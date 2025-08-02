* uv を使い python のプロジェクトを作成する
   
  `uv init (プロジェクト名)`を実行すると、(プロジェクト名)のフォルダが作成され、プロジェクト用にファイルが生成される
   ```
   PS D:\projects> uv init sample-project
   Initialized project `sample-project` at `D:\projects\sample-project`
   PS D:\projects> cd sample-project
   PS D:\projects\sample-project> ls
       ディレクトリ: D:\projects\sample-project
   
   Mode                 LastWriteTime         Length Name
   ----                 -------------         ------ ----
   -a----        2025/08/02     16:47            109 .gitignore      => git登録用に用意される
   -a----        2025/08/02     16:47              5 .python-version => pythonのバージョンが登録される
   -a----        2025/08/02     16:47             92 main.py         => サンプルにmain.pyが生成される
   -a----        2025/08/02     16:47            160 pyproject.toml  => プロジェクトの情報が定義される
   -a----        2025/08/02     16:47              0 README.md       => 空のREADME.mdが生成される
   
   PS D:\projects\sample-project>
   ```
