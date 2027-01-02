# kubectl Speed Habits & `kuberc` (GA in v1.38)

Stop fighting the exam clock. Configure these habits before booking your CKA or CKS.

## 1. Essential Bash Aliases & Exports
Add these to your `~/.bashrc` (or `~/.zshrc`):

```bash
# Core alias & autocompletion
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k

# Fast YAML generation (imperative → declarative)
export do="--dry-run=client -o yaml"
# Usage: k run nginx --image=nginx $do > pod.yaml

# Force-delete stuck Pods fast in exams
export now="--force --grace-period=0"
# Usage: k delete pod stuck-pod $now
