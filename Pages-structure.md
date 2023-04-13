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
>- Login (access level 0) required.

**/transparency**
(Transparency page)
>- Login (access level 1) required.

**/polls**
(Polls page)
>- Login (access level 1) required.

**/console**
(Console page)
>- Login (access level 10) required.

# Flowchart
```mermaid
%%{ init: { 'flowchart': { 'curve': 'bump' } } }%%
flowchart BT
subgraph HOME
n[Notícias]
l[Logout]
end 

ca[Calendário] 
c[Contato]
lo[Loja] 
a[Sobre] 

subgraph Privado
ce[Certificações] 
tt[Transparência]
V[Votação] 
end

ca --> HOME
c --> HOME
lo --> HOME
a --> HOME
ce -.-> HOME
tt -.-> HOME
V -.-> HOME

```
