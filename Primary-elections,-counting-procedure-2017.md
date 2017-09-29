(Sorry, this page is in Icelandic because Icelandic Pirates are Icelandic!)

# Talningarleiðbeiningar!

## 0. Breyta lýsingu kosningarinnar til að segja:

    Athugið að þetta er niðurstaða prófkjörskosningar, birt með fyrirvara
    um að endanlegur framboðslisti geti tekið breytingum við að frambjóðendur
    lækka sig eða hafni sæti á lista.

Þetta er gert með því að skrá sig inn á <https://x.piratar.is/admin/>, finna umrædda kosningu og breyta textalýsingu.


## 1. Aðgangur að vél og kosningakerfi

    $ ssh member.piratar.is
    $ sudo su - wasa2il


## 2. Bera saman hvort kóði í keyrslu sé eins og á að vera

    $ cd ~/wasa2il
    $ git fetch origin master
    $ git diff FETCH_HEAD

Hér ætti `git diff` ekki að sýna neinar breytingar.


## 3. Fela niðurstöður tímabundið, svo engir aðrir sjái útkomuna

    $ cd ~/wasa2il/wasa2il/templates/election
    $ cp ~/election_view_limited.html election_view.html
    $ git diff

Hér ætti `git diff` að sýna frávik í nákvæmlega þrem línum, þar sem bætt er
við skilyrði að notandi þurfi að vera "staff" til að sjá vissar upplýsingar.


## 4. Telja.

    $ cd ~/wasa2il
    $ . ../virtualenv/bin/activate
    $ ./manage.py processelections 12345

Í stað 12345 þarf að finna ID kosninganna sem um ræðir. Þetta sést glögglega í vefslóð hverrar kosningar á x.piratar.is.


## 5. Birta niðurstöður

Þegar búið er að telja allt sem á að telja, má afmá breytingarnar sem voru gerðar á sniðiskjali kosningasíðunnar með git:

    $ cd ~/wasa2il/wasa2il/templates/election
    $ git checkout election_view.html

