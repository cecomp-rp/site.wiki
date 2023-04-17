**/**
(Index page)
>- No login required.

**/about**
(About us page)
>- No login required.

**/store**
(Store page)
>- No login required.

**/contact**
(Contact page)
>- No login required.

**/calendar**
(Calendar page)
>- No login required.

**/cerficates**
(Certificates page)
>- Login required (permission: 'default').

**/account**
(Account settings page)
>- Login required (permission: 'default').

**/transparency**
(Transparency page)
>- Login required (permission: 'bcc').

**/polls**
(Polls page)
>- Login required (permission: 'bcc').

**/console**
(Console page)
>- Login required (permission: 'admin').

# Flowchart

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart BT

    subgraph Homepage
    store
    calendar   
    about
    contact
    end
    
    certificates<-.level 0 required .->Homepage
    transparency<-.level 1 required.->Homepage
    polls<-. level 1 required .-> Homepage
    c{{console}} <== level 10 required ==>Homepage

    Homepage <-. Redirect .-> L[[Login]]

    %% Colorgrading
    style Homepage fill:#5e39e5
    style L fill:#236d7a,stroke:#333,stroke-width:4px
    style certificates fill:#305b35,stroke:#333,stroke-width:4px
    style transparency fill:#845600,stroke:#333,stroke-width:4px
    style polls fill:#845600,stroke:#333,stroke-width:4px
    style c fill:#a6281c,stroke:#333,stroke-width:4px
```
