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
   -a----        2025/08/02     16:47            109 .gitignore
   -a----        2025/08/02     16:47              5 .python-version
   -a----        2025/08/02     16:47             92 main.py
   -a----        2025/08/02     16:47            160 pyproject.toml
   -a----        2025/08/02     16:47              0 README.md
   
   PS D:\projects\sample-project>
   ```
