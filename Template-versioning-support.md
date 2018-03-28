_This is a draft page describing the details if how templates are handled to enable template multi-version support on a peer._

### Template referencing

Template can be referenced when importing/cloning in these ways:
1. `subutai import foo`
2. `subutai import foo@tom`
3. `subutai import foo@tom:1.0.0`
4. `subutai import id:{template-id}`

When using way (1), the template is searched within the verified templates only (belonging to user **subutai**). The latest version of the template is fetched.

When using way (2), the template is searched within the templates of user **tom**. The latest version of the template is fetched.

When using way (3), the template is searched within the templates of user **tom**. The specified version of the template is fetched.

When using way (3), the exact template is fetched.


### Importing parent templates
TODO