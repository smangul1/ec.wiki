find . -exec touch {} \;
- every week 


- 2T

Another option: add to crontab to automatically run job weekly
- Open crontab: `crontab -e`
- Add: `@weekly /usr/bin/find $SCRATCH -exec touch {} \;` 