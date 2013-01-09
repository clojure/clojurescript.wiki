Below is a [Puppet](http://www.puppetlabs.com/puppet/introduction/) manifest to get ClojureScript up and running.

You might use this in a [Vagrant](http://vagrantup.com/) Virtual Machine setup, for example.

```ruby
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
      # package{"default-jdk":
      #  ensure => present,
      # }

      package {"unzip":
        ensure => present,
      }
    }
```

Please note that the `default-jdk` line was commented out. Due to a bug in ClosureScript (reference: [mailing list archive](http://www.mail-archive.com/clojure@googlegroups.com/msg45104.html)) you should **not** use this JDK (at least at this writing - July 23, 2011)

The solution is to install the Oracle JDK (manually, because - at least on the Ubuntu VM I was working in - you need to uncomment out an APT(-GET) source. See [these excellent instructions on installing Oracle JDK on Ubuntu](http://beeznest.wordpress.com/2010/04/23/howto-install-suns-java-on-ubuntu-lucid-lynx-10-04/)
