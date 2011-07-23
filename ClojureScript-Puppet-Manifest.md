Below is a [Puppet](http://www.puppetlabs.com/puppet/introduction/) manifest to get ClojureScript up and running.

You might use this in a [Vagrant](http://vagrantup.com/) Virtual Machine setup, for example.


    class lucid32 {
      package { "git-core":
        ensure => present,
      }
      package { "curl":
        ensure => present,
      }

      package {"libssl-dev":
        ensure => present,
      }

      package {"libreadline5-dev":
        ensure => present,
      }
      package{"default-jdk":
        ensure => present,
      }

      package {"unzip":
        ensure => present,
      }
    }

I will endeavor to keep this manifest up to date as I work more with ClojureScript (on my Vagrant built VM)