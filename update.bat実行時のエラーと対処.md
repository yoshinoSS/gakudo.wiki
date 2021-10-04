update.bat実行時のエラー

Error## 

INFO: pip is looking at multiple versions of pynacl to determine which version is compatible with other requirements. This could take a while.
ERROR: Cannot install discord-py[voice]==1.2.5 and pynacl==1.2.1 because these package versions have conflicting dependencies.

The conflict is caused by:
    The user requested pynacl==1.2.1
    discord-py[voice] 1.2.5 depends on PyNaCl==1.3.0; extra == "voice"

To fix this you could try to:
1. loosen the range of package versions you've specified
2. remove package versions to allow pip attempt to solve the dependency conflict
ERROR: ResolutionImpossible: for help visit https://pip.pypa.io/en/latest/user_guide/#fixing-conflicting-dependencies
WARNING: Ignoring invalid distribution -ffi (c:\users\yoshino\appdata\local\programs\python\python39\lib\site-packages)
WARNING: Ignoring invalid distribution -ffi (c:\users\yoshino\appdata\local\programs\python\python39\lib\site-packages)
Traceback (most recent call last):
  File "C:\Users\yoshino\Desktop\musicbot\MusicBot\update.py", line 17, in update_deps
    subprocess.check_call('"{}" -m pip install --no-warn-script-location --user -U -r requirements.txt'.format(sys.executable), shell=True)
  File "C:\Users\yoshino\AppData\Local\Programs\Python\Python39\lib\subprocess.py", line 373, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command '"C:\Users\yoshino\AppData\Local\Programs\Python\Python39\python.exe" -m pip install --no-warn-script-location --user -U -r requirements.txt' returned non-zero exit status 1.

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\yoshino\Desktop\musicbot\MusicBot\update.py", line 76, in <module>
    main()
  File "C:\Users\yoshino\Desktop\musicbot\MusicBot\update.py", line 72, in main
    update_deps()
  File "C:\Users\yoshino\Desktop\musicbot\MusicBot\update.py", line 19, in update_deps
    raise OSError("Could not update dependencies. You will need to run '\"{0}\" -m pip install -U -r requirements.txt' yourself.".format(sys.executable))
OSError: Could not update dependencies. You will need to run '"C:\Users\yoshino\AppData\Local\Programs\Python\Python39\python.exe" -m pip install -U -r requirements.txt' yourself.


***
対処案
https://zenn.dev/disneyresidents/articles/discordpy134

結果：引き続きエラー
[[エラー10月5日]]