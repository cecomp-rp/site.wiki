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
flowchart TB

    inputs[[Execução]]
    inputs -.-> dir[(Diretório com imagens)]
    inputs -. Label & Parâmetros .-> pr([PyRadiomics])
    inputs -. Dados adicionais .-> br([Brilho & Contraste])
    dir --> pp{{Pré-Processamento}}
    br --> pp

    subgraph extrator.py
        pp == Imagens Tratadas ==> dim(Volumetrização)
        dim == Novo Volume ==> pr    
    end
    
    subgraph Resultados
    pr -- Características extraídas --> Diretório_features.csv
    log_Diretório.txt
    end
    
    extrator.py -. Dados Diagnósticos .-> log_Diretório.txt
```