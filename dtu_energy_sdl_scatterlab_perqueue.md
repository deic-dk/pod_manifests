[PerQueue](https://gitlab.com/asm-dtu/perqueue) workflow manager with a terminal in the browser, on Ubuntu 24.04. Use it together with "MongoDB for PerQueue (DTU Energy SDL Scatterlab)".

PerQueue connects to the database automatically, which can take a few minutes. Then, in the terminal:

```
python submit.py   # submit a workflow
pq ls              # list the tasks
```

If you restart MongoDB, run `setup.sh` to reconnect. The setup log is `/tmp/perqueue-setup.log`.

The work folder `/home/sciencedata/work` is stored in a folder under [`/storage/`](/storage/) on ScienceData, which you choose below. Choose the same folder next time to get your files back. All other files are deleted with the container.
