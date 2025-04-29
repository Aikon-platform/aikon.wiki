# Developing locally / running remotely

> Some features of AIKON are only available on GPU machines (e.g. vectorization, SegSwap similarity, line extraction).
> To enable all features during development, you can run your code on a remote GPU machine (e.g. passerelle) while coding locally.

# 1️⃣ SSH config

<aside>
🎯 <b>GOAL</b>: create a SSH tunnel to access remote machine via proxy server
</aside>

1. Create or open `nano ~/.ssh/config` (modify values between `<...>` with your own):
    ```bash
    # ℹ️ Remove this section if you don't need a proxy server to access remote GPU
    Host proxy
        Hostname <proxy.domain-name>.fr
        User <username-on-proxy>
        PubkeyAcceptedKeyTypes +ssh-rsa
    
    Host <gpu> # host names are arbitrary, change to your liking
        Hostname <ip-address>
        User <username-on-gpu>
        # to access gpu-host:<remote-port> on localhost:<local-port> from your browser
        LocalForward <local-port> 127.0.0.1:<remote-port>
        ForwardX11Trusted yes
        ForwardAgent yes
        ProxyJump proxy # ℹ️ remove this line if not using a proxy server
    ```
    `LocalForward` allows to access locally with `localhost:<local-port>` the process running on `<remote-port>` on the GPU
    If several terminal sessions are opened on your computer, only the first one will be bound the remote port

<aside>
🎉 You should now be able to connect with your password using <code>ssh <gpu></code>
</aside>

# 2️⃣ SSH keys

<aside>
🎯 <b>GOAL</b>: remove the need to enter the password to connect in SSH
</aside>

1. Check if you already have a public key (`cat ~/.ssh/id_ed25519.pub`) or create a new SSH key pair
    ```bash
    ssh-keygen -t ed25519
    ```
    
2. Copy your public key to proxy server
    ```bash
    ssh proxy "mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys"
    cat ~/.ssh/id_ed25519.pub | ssh proxy "cat >> ~/.ssh/authorized_keys"
    ```
    
3. Copy your public key on gpu server
    ```bash
    ssh <gpu> "mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys"
    cat ~/.ssh/id_ed25519.pub | ssh <gpu> "cat >> ~/.ssh/authorized_keys"
    ```

<aside>
🎉 You should now be able to connect with <code>ssh <gpu></code>
</aside>

# 3️⃣ Add SSH remote key to Github (optional)

<aside>
🎯 <b>GOAL</b>: allow cloning repository from GitHub with SSH
</aside>

1. Connect to GPU
    ```bash
    ssh <gpu>
    ```
2. Create SSH key pair on remote
    ```bash
    ssh-keygen -t ed25519
    ```
3. Copy the public key to your clipboard
    ```bash
    cat ~/.ssh/id_ed25519.pub
    ```
4. Go to GitHub > Settings > SSH and GPG keys > [New](https://github.com/settings/ssh/new)
5. Paste the public key content

<aside>
🎉 You should now be able to clone the repository and install the application on GPU:
<pre>
git clone git@github.com:Aikon-platform/aikon.git
cd aikon
bash setup.sh # you need to define <local-port> to be the same as FRONT_PORT
</pre>
You can now run the application on GPU and access it from your browser at <code>localhost:<local-port></code>
<pre>
bash run.sh
</pre>
</aside>

# 4️⃣ Configure PyCharm to work remotely

<aside>
📣 **Disclaimer**

In this tutorial, you will learn to configure Pycharm to synchronize one of your local project on a remote server: 
you code on your computer and Pycharm `scp` automatically the files. Notebooks can be run directly from your IDE 
with a Python interpreter configured on your GPU.

> 💰 You can get free JetBrains licence (Pycharm Professional Edition and more) 
> by applying for [Student & Teachers educational licence](https://www.jetbrains.com/shop/eform/students)
</aside>

# Configure PyCharm to work remotely

<aside>
🎯 <b>GOAL</b>:  *code locally, execute remotely*
</aside>

<aside>
⏪ **PREREQUISITES**
1️⃣ Having the SSH tunnel to the remote machine configured
2️⃣ Having PyCharm installed

[SSH configuration](https://www.notion.so/SSH-configuration-787e8e18171b4459ae73156d4989818d?pvs=21)

</aside>

## Optional: create remote project folder

Connect to GPU

```bash
ssh **<gpu-hostname>**
```

Create project folder

```bash
mkdir **<project-name>**
```

Create virtual environment

```bash
cd **<project-name>**
python3.**xx** -m venv venv
```

## Configure python interpreter on SSH

1. Open the project in PyCharm that you want to duplicate on the remote machine
2. Go to `Pycharm` > `Settings`
3. In the sidebar select `Project` > `Python interpreter`
    
    ![Capture d’écran 2024-06-06 à 22.48.46.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/99fd20a9-625b-4c2f-870e-bd2f0691009e/fb4df53d-ae02-4177-a3e4-df641425b060/9d30a160-b8be-4533-a5f2-ae3779620efa.png)
    
4. Python interpreter > `Add interpreter` > `On SSH…`
    
    ![Capture d’écran 2024-06-06 à 22.50.38.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/99fd20a9-625b-4c2f-870e-bd2f0691009e/3369599c-fe98-4ef2-abc1-7f9a66a41231/Capture_decran_2024-06-06_a_22.50.38.png)
    
5. Connect to SSH server
    
    ![Capture d’écran 2024-06-06 à 22.52.47.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/99fd20a9-625b-4c2f-870e-bd2f0691009e/18ef368e-05ea-4517-84b4-19264bcbb7cc/ee256d53-8343-4978-b602-94aad0a2f9d4.png)
    
6. Configure python interpreter (here for a python environment)
⚠️ **No trailing slash at the end of paths**
    
    
    | `Location` | Remote path to virtual environment (cuda / pip) |
    | --- | --- |
    | `Base interpreter` | Remote path to python executable
    `python -c "import sys;print(sys.executable)"` |
    | `Sync folder` | Path to project folder |
    | ✅  | Make sure automatic upload is checked |
    
    ![Capture d’écran 2024-06-06 à 22.57.59.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/99fd20a9-625b-4c2f-870e-bd2f0691009e/998a2731-5984-4895-99a7-c7f49e833dc2/52d265c0-5999-4db3-be83-0252a2564eae.png)
    
7. Click `Create` and the files from your project should be duplicated on the remote machine

# Working locally on remote machine

> The project file structure should now be synchronized to the remote folder, thus any modification done locally should be mirrored to the distant folder
⚠️ Modifications are synchronized only when the file is saved, thus, if files are modified using `git pull` or `scp` for instance, changes will not be dispatched
> 

## Remote terminal

1. You can now open a terminal session on the distant server by clicking in the bottom menu on `Terminal` > then on the upper part of the terminal window `New Predefined Session` 🔽 > Select the SSH session that you want
    
    ![Capture d’écran 2024-06-06 à 23.09.41.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/99fd20a9-625b-4c2f-870e-bd2f0691009e/c323967d-eeb6-4a1c-9390-df1ce4c1ffb3/ec2437ac-71ea-4a23-b38c-703b3ff50ac5.png)
    
2. You might land on the root of the distant machine, so move to the application folder
    
    ```bash
    cd **<project-name>**
    ```
