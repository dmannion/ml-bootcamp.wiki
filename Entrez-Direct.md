### Install [Entrez Direct: E-utilities on the Unix Command Line](https://www.ncbi.nlm.nih.gov/books/NBK179288/)

```
% sh -c "$(curl -fsSL ftp://ftp.ncbi.nlm.nih.gov/entrez/entrezdirect/install-edirect.sh)"

Entrez Direct has been successfully downloaded and installed.

In order to complete the configuration process, please execute the following:

  echo "source ~/.bash_profile" >> ${HOME}/.bashrc
  echo "export PATH=\${PATH}:/Users/davemannion/edirect" >> ${HOME}/.bash_profile
  echo "export PATH=\${PATH}:/Users/davemannion/edirect" >> ${HOME}/.zshrc

or manually edit the PATH variable assignments in your .bash_profile and .zshrc files.

Would you like to do that automatically now? [y/N]
y
OK, done.

To activate EDirect for this terminal session, please execute the following:

export PATH=${PATH}:${HOME}/edirect
```

Examples:
```
 % ~/edirect/esearch -db sra -query SRR10971381 | ~/edirect/efetch -format fasta
```