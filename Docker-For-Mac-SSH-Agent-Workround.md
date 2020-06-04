Currently Docker for Mac SSH Agent forwarding within containers is still non functional.

The workaround is to run an ssh agent in a "persistent" session.

```bash
# Persistent session
cicdenv$ cicdctl

# Start an SSH agent
📦 $USER:~/cicdenv$ eval "$(ssh-agent -s)"

# Load a key
📦 USER:~/cicdenv$ ssh-add ~/.ssh/kops_rsa

# Connect to bastion with forwarded agent (keys)
📦 fred:~/cicdenv$ cicdctl bastion ssh <workspace>
```
