Removed in favor of an integrated approached (managed transparently by the tool):
```bash
ssh_agent_forwarding=
if [[ "$OSTYPE" == "darwin"* ]]; then
    if [[ "${SSH_AUTH_SOCK-unset}" != 'unset' ]]; then
        # https://docs.docker.com/docker-for-mac/osxfs/#ssh-agent-forwarding
        _SSH_AUTH_PATH=/run/host-services/ssh-auth.sock
        ssh_agent_forwarding="--mount type=bind,src=${_SSH_AUTH_PATH},target=${_SSH_AUTH_PATH} -e SSH_AUTH_SOCK=${_SSH_AUTH_PATH}"
    fi
else
    if [[ "${SSH_AUTH_SOCK-unset}" != 'unset' ]]; then
        agent_socket=$(dirname $SSH_AUTH_SOCK)

        ssh_agent_forwarding="--volume ${agent_socket}:${agent_socket} --env SSH_AUTH_SOCK=${SSH_AUTH_SOCK}"
    fi
fi

docker run ... $ssh_agent_forwarding ...
```