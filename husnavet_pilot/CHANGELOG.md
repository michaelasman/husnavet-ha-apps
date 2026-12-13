# 0.9.8

Green sparar tidigare lästa Apply-kvitton vid förskjuten publicering. Ingress visar vilket underlag som saknas och nästa planerade kontroll.

Green följer publiceringstakten, kontrollerar klockornas giltighet och skiljer tillfälliga luckor från driftfel. Två nya värmekvittenser krävs för återhämtning. Ingress visar täckning och notisstatus.

Green följer Request och Brain i minutkedjan och verifierar schemalagd Apply separat. En missad governance-körning behåller sin tidsgräns om förväntan försvinner.

Green kräver en ny läsning från Homey när en värmekvittens låg i framtiden vid föregående läsning. Ursprungliga tider för värmekälla och zon bevaras. Green följer den inbyggda Core Health-enheten och matchar sina egna beräkningskvitton med Cores publicerade kohort. Avsiktligt pausade tjänster behåller sin incidenthistorik. En mobilnotis kan verifieras via Home Assistant Core direkt från appens webbgränssnitt. Pris, väder, VV-beräkning och värmeråd använder den befintliga konfigurationen. Homey-observatören är avstängd som standard. Den sparar utestående aviseringar och följer upp okänd leverans med samma tagg ungefär var tionde minut.
