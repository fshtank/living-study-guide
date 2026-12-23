# colima



`brew install colima docker qemu lima`

`brew install wget jq coreutils`

---

`colima stop || true`

`colima start --cpu 8 --memory 32 --disk 100 --vm-type vz --port 9090:9090`


Ana/Tberry 24GB Mac Dev Configuration:

```
colima start --cpu 8 --memory 16 --disk 130 --vm-type vz
```

```
colima status
docker version
```


---

Error Running Colima


Fix was `killall` :

```
# Kill any lingering Colima processes
colima stop --force

# Or if that fails, find and kill them manually
killall colima qemu-system-aarch64 2>/dev/null || true

# Restart
colima start
```
