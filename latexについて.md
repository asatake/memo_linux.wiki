# 導入

1. texlive-coreを入れる
2. texlive-langcjkを入れる(日本語環境)
3. poppler-dataを入れる(pdfに日本語を表示するためのもの)
4. 次のコマンドを打って、一覧に「extractbb」があるか確認  
`$ kpsewhich -var-value=shell_escape_commands`
5. ない場合は /etc/texmf/web2c/texmf.conf に以下の記述
```
shell_escape_commands = \
bibtex,bibtex8,\
kpsewhich,\
makeindex,\
mpost,\
repstopdf,\
extractbb,\ #これを追加
```
