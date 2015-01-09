# TODO 
* update to latest sphinx_doc_gen.py
    * find most similar revision: which good do I use "deleted" (aed7eaf0d9171c4bfa7814e141afad773cb31441) or "common" (2d1ef275f2299c71dade74743cdca0c771648333)?

```bash
i=0;git rev-list HEAD --all -- doc/python_api/sphinx_doc_gen.py | while read hash; do echo -n "$hash $i "; i=`expr $i + 1`; git cat-file -p $hash:doc/python_api/sphinx_doc_gen.py | dwdiff -A best -P -s123 /dev/stdin /home/nazo/Desktop/blender-debug/pypredef_gen.py 2>&1 | head -1 | sed -E 's/^.*\s\s.*\s\s(.*)\s.*%.*deleted.*$/\1/'; done | sort -n -k 3 | head -3
```
or
```bash
i=0;git rev-list HEAD --all -- doc/python_api/sphinx_doc_gen.py | while read hash; do echo -n "$hash $i "; i=`expr $i + 1`; git cat-file -p $hash:doc/python_api/sphinx_doc_gen.py | dwdiff -A best -P -s123 /dev/stdin /home/nazo/Desktop/blender-debug/pypredef_gen.py 2>&1 | head -1 | sed -E 's/^.*\s\s(.*)\s.*%.*common.*$/\1/'; done | sort -n -k 3 | tail -3
```
* improve type hinting for PyCharm
    * make to use generic type syntax
    * make to handle Noneable ("str or None") and never None ("str")
    * handle read-only property (and write-only one?)
    * enums? there are no way to support enums for PyCharm.