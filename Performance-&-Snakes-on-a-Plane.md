The following are some random empirical ideas on performance.

# General Strategies

**TEST TEST TEST** Always test prior to pushing any changes so you understand how your system will respond.  It's very easy to deploy a configuration that will overwhelm your server(s).  

**Don't capture events you don't need** It's advice from Captain Obvious but sometimes what's obvious to one person is not obvious to someone else.  Constrain the number of event types to only the events of interest.

**Prefer NullFilter over StringFilter** String filtering takes time.  If you are capturing events with no filter criteria specified (e.g., startswith) then prefer NullFilter over StringFilter.  The only reason to use StringFilter if you need to match on criteria prior to firing an event.

**Balance NullFilter vs. StringFilter** The time spent filtering, and impact to your application, may be minor compared to the resource to send events to a centralized data collector.  Meaning CPU may be more cost effective than network overhead.  This is something you need to decide.

**StringFilter criteria** Prefer startswith and endswith over match criteria.  It's likely regular expression processing incurs more penalty. 

More to come...