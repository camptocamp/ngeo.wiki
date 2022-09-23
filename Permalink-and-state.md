```mermaid
graph TD;
    PSO[(Permalink State Original)];
    PS[(Permalink State)];
    UL[On first login with private layers];
    PC[Permalink Component];
    subgraph PC
    PC1;
    PC2;
    end
    URL-->PSO;
    UL-->PSO;
    PSO-->PC1;
    PC1-->PS;
    PS-->PC2;
```