Build image:
```
docker build -t ubuntu-docs-image ./Docs
```

Create and start container
```
docker run -itd --name daq-docs-container ubuntu-docs-image
```

Or, for port forwarding
```
docker run -itd -p 8000:8000 --name daq-docs-container -v .:/Project ubuntu-docs-image
```

Enter the container
```
docker attach daq-docs-container
```

Auto-rebuild:
```
cd Project
```
Ignore the `Docs/_build/xml/` directory using a regular expression
```
sphinx-autobuild --re-ignore xml/ Docs Docs/_build/html
```