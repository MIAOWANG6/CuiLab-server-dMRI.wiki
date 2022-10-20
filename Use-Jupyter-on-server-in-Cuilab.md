## Build Jupyter Environment

`ssh login02` 
> In our server, login01 often failed to start kernel of jupyter.
>
`conda create -n env_name python=3.8`

`conda activate env_name`

`pip install notebook`

## Map to Local Server

`jupyter notebook`

![localhost&token](https://user-images.githubusercontent.com/52966164/196865464-dd0280d5-19c2-4f2b-82d4-2a44e9f21063.png)

![image](https://user-images.githubusercontent.com/52966164/196866255-543fd6aa-aa18-4bf6-ab5e-a3d7df242705.png)

`ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -N -f -L localhost:8002:localhost:8888 wangmiao@10.12.100.88`

![image](https://user-images.githubusercontent.com/52966164/196866143-bd3fdd84-bf6a-4bcf-96a4-c4c65e949377.png)


