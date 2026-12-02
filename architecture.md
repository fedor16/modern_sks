```mermaid
graph TD
    %% Уровень ядра
    ISP((Интернет)) --> R[Маршрутизатор MikroTik<br/>4 этаж]
    
    %% Главный распределительный узел - 4 этаж
    subgraph Floor4 [4 этаж - Главный узел]
        SW4_1[Коммутатор D-Link DGS-3000-28LP<br/>с поддержкой PoE]
        SW4_2[Коммутатор D-Link DGS-1250-28X]
        NVR[IP-видеорегистратор]
        PP4[Патч-панели на 24 порта]
        
        R --> SW4_1
        R --> SW4_2
        SW4_1 --> NVR
        SW4_1 --> PP4
        SW4_2 --> PP4
    end
    
    %% Коммутационный узел - 3 этаж
    subgraph Floor3 [3 этаж]
        SW3_1[Коммутатор D-Link 24 порта]
        SW3_2[Коммутатор D-Link 24 порта]
        PP3[Патч-панели на 24 порта]
        
        SW3_1 --> PP3
        SW3_2 --> PP3
    end
    
    %% Коммутационный узел - 2 этаж
    subgraph Floor2 [2 этаж]
        SW2_1[Коммутатор D-Link 24 порта]
        SW2_2[Коммутатор D-Link 24 порта]
        PP2[Патч-панели на 24 порта]
        
        SW2_1 --> PP2
        SW2_2 --> PP2
    end
    
    %% Магистральные связи (Оптика)
    SW4_1 == Оптический кабель ==> SW3_1
    SW4_1 == Оптический кабель ==> SW2_1
    
    %% Горизонтальная подсистема
    PP4 -. Витая пара .-> D4[ПК, IP-телефоны, Сетевые МФУ, Камеры]
    PP3 -. Витая пара .-> D3[ПК, IP-телефоны, Сетевые МФУ, Камеры]
    PP2 -. Витая пара .-> D2[ПК, IP-телефоны, Сетевые МФУ, Камеры]
    
    %% Стилизация узлов
    classDef router fill:#f9d0c4,stroke:#333,stroke-width:2px;
    classDef switch fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px;
    classDef panel fill:#e1d5e7,stroke:#9673a6,stroke-width:1px;
    
    class R router;
    class SW4_1,SW4_2,SW3_1,SW3_2,SW2_1,SW2_2 switch;
    class PP4,PP3,PP2 panel;
```
