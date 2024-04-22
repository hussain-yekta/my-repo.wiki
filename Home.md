Welcome to the my-repo wiki!
## <font color="#ffc000">Onboarding Process</font>

In this wiki page we are going over the process of onboarding to [NinjaTrader](https://ninjatrader.com/) environment and setting up your laptop to access and work.

## <font color="#ffc000">Setup access to Okta and other 3rd party applications</font>

In order to access your laptop you need to setup a 14 characters password, then go to [okta](http://ninjatrader.okta.com/) to setup access to other applications. Please follow the instructions given to you by HR personnel to setup access to other 3rd party applications as well.

## <font color="#ffc000">Terminal Setup</font>

To be able to connect programmatically through your terminal you need to follow these steps to configure your terminal:

### <font color="#fac08f">List of applications needed to be installed in terminal</font>

- [ ] Install Homebrew [link](https://brew.sh/)
    
- [ ] Install VsCode (Installer file should be in your laptop or ask IT support about it )
    
- [ ] Install tfenv then required terraform version (Terraform 1.7.3)
    
- [ ] Install kubectl
    
- [ ] Install Docker Desktop [Link](https://docs.docker.com/desktop/install/mac-install/)
    
- [ ] Install MySQL [Link](https://dev.mysql.com/downloads/mysql/)
    
- [ ] Install MySQL Workbench [Link](https://dev.mysql.com/downloads/workbench/)
    

### <font color="#fac08f">Installing tfenv and terraform</font>

Please refer to this [Documentation](https://github.com/tfutils/tfenv) and ask the team about the required terraform version and replace it with given version (v1.7.3)

```sh
git clone --depth=1 <https://github.com/tfutils/tfenv.git> ~/.tfenv
mkdir -p ${HOME}/.local/bin
ln -s ~/.tfenv/bin/* ~/.local/bin
```

then add the path to tfenv to your PATH in ~/.zshrc file or ~/.bashrc

```bash
export PATH=$HOME/.local/bin/:$PATH
```

Terraform install:

```sh
tfenv install
tfenv use 1.7.3
terraform version
```

### <font color="#fac08f">GitHub setup</font>

```bash
brew install git
```

- Generate a new SSH key and add it to the ssh-agent [Link](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

```bash
vi ~/.ssh/config
```

add the next lines to it and save

```bash
Host github.com
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_ed25519
```

- Add the new SSH key to your GitHub account [Link](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?tool=cli)
    
- Authorizing the SSH key for use with SAML single sign-on [Link](https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/authorizing-an-ssh-key-for-use-with-saml-single-sign-on#)
    

### <font color="#fac08f">Steps to Installing kubectl:</font>

Follow these steps to install required kubectl version (please replace v1.27.11 with desired version). Please refer to this [instruction](https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/)

```bash
curl -LO "<https://dl.k8s.io/release/v1.27.11/bin/darwin/arm64/kubectl>"
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
sudo chown root: /usr/local/bin/kubectl
kubectl version --client
```

### <font color="#fac08f">Configure k8s and cluster access:</font>

- Install the [gcloud CLI](https://cloud.google.com/sdk/docs/install) and authenticate to GCloud.  
    Download the package and unpack it using following command:
    

```bash
gunzip -c google-cloud-cli-471.0.0-darwin-arm.tar.gz | tar xopf -)
```

- Install kubectl and configure [cluster access](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)
    

```bash
gcloud container clusters get-credentials <cluster-name> --region=<cluster-region>
```

To change default region:

```bash
gcloud config set compute/region <compute-region>
```

### <font color="#fac08f">IP Address Whitelisting</font>

Ask admins to whitelist your IP address

#### <font color="#fac08f">To troubleshoot:</font>

- kubectl get po -v=10
    
- gcloud auth application-default login
    
- gcloud auth login