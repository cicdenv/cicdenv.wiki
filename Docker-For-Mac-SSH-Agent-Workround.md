Currently Docker for Mac SSH Agent forwarding within containers is still non functional.

The workaround is to run an ssh agent in a "persistent" session.

```bash
# Persistent session
cicdenv$ cicdctl

# Start an SSH agent
📦 $USER:~/cicdenv$ eval "$(ssh-agent -s)"

# Load a key
📦 USER:~/cicdenv$ ssh-add ~/.ssh/kops_rsa
Enter passphrase for /home/terraform/.ssh/kops_rsa: 
Identity added: /home/terraform/.ssh/kops_rsa (/home/terraform/.ssh/kops_rsa)
```

Manually jump thru bastion:
```
# Connect to bastion with forwarded agent (keys)
📦 fred:~/cicdenv$ cicdctl bastion ssh <workspace>

$USER@bastion$ ssh ubuntu@<private-ip>

ubuntu@<private-ip>$ 
```

Direct jump thru bastion:
```
# Connect to bastion with forwarded agent (keys)
📦 fred:~/cicdenv$ cicdctl bastion ssh <workspace> --jump <private-ip>

ubuntu@<private-ip>$ 
```