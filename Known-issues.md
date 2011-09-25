## Master Password and Convergence

**Issue**: Until pull request <https://github.com/moxie0/Convergence/issues/64> gets included, Convergence isn't able to create it's internal keys with a master password enabled. Without the keys, Convergence won't work.  
**Fix**: Disable the master password and restart Firefox. Convergence will then generate the keys it needs. You can now enable your master password again.  