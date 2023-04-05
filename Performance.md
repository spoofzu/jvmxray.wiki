**TODO: FYI, TO BE UPDATED 4/5/2023**

The following are random ideas on performance.  

# General Strategies  

**Don't capture events you don't need** It's advice from Captain Obvious but sometimes what's obvious to one person is not obvious to someone else.  Constrain the number of event types to only the events of interest.

**Prefer NullFilter over StringFilter** String filtering takes time.  If you are capturing events with no filter criteria specified (e.g., startswith) then prefer NullFilter over StringFilter.  The only reason to use StringFilter if you need to match on criteria prior to firing an event.

**Balance NullFilter vs. StringFilter** The time spent filtering, and impact to your application, may be minor compared to the resource to send events to a centralized data collector.  Meaning CPU may be more cost effective than network overhead.  This is something you need to decide.

**StringFilter criteria** Prefer startswith and endswith over match criteria.  It's likely regular expression processing incurs more penalty. 

**TEST TEST TEST** Always test prior to pushing any changes so you understand how your system will respond.  It's very easy to deploy a configuration that will overwhelm your server(s).

# JVMXRay Features

If you're collecting events and sending them to the server a perform feature is available via web browser to provide simple performance metrics.  While not comprehensive, it's handy to have for quickly diagnosing problems in the field or when developing features for JVMXRay.

![jvmxrayperformance](https://user-images.githubusercontent.com/8450615/107563031-6e507d80-6b95-11eb-8428-4d8e29bb2da7.png)

More to come...