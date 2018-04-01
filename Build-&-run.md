First, download the code and enter the project directory:

```bash
git clone https://github.com/dakk/caravand
cd caravand
```

To build the project, first install dependencies from `caravand.opam` file, then run:

```bash
make
./_build/install/default/bin/caravand -c XTN -p 4
```

Otherwise you can automate the process by using opam:

```bash
opam pin add caravand . -n
opam install caravand
caravand -c XTN -p 4
```