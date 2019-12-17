### From [MadScrewdriver](https://github.com/jcasoft/Web-Chat-Client-for-Mycroft/issues/3)

To get it working you have to:

``` 
git clone https://github.com/jcasoft/Web-Chat-Client-for-Mycroft.git ~/Downloads/chat
cd ~/mycroft-core/mycroft/messagebus/service 
mv ~/Downloads/chat/* .
nano main_1.py 
```
and remove "kill," from line 31

```
mv __main__.py original_main.py
mv main_1.py __main__.py
```
install all the dependencis with pip install --user <pacage>
and you are all set