
# Como citar o artigo que descreve o software:

Pereira, G.W.; Valente, D.S.M.; Queiroz, D.M.d.; Coelho, A.L.d.F.; Costa, M.M.; Grift, T. [Smart-Map: An Open-Source QGIS Plugin for Digital Mapping Using Machine Learning Techniques and Ordinary Kriging. Agronomy 2022, 12, 1350.](https://www.mdpi.com/2073-4395/12/6/1350/htm) https://doi.org/10.3390/agronomy12061350


# Introdução


Essa Wiki representa uma breve tentativa de como instalar e usar o Smart-Map. 

Se quiser relatar algum erro use a página [issues](https://github.com/gustavowillam/SmartMapPlugin/issues). 

Envie se possível o seu arquivo de projeto (.zip), explique o que estava tentando fazer e envie as mensagens da aba de logs do Smart-Map no QGIS. 

Caso for um erro do python (com a aba amarela) copie o erro.

# Conteúdo

[1. Instalação](https://github.com/gustavowillam/SmartMapPlugin/wiki/1.-Instala%C3%A7%C3%A3o)

[2. Importação de dados de uma layer do QGIS](https://github.com/gustavowillam/SmartMapPlugin/wiki/2.-Importa%C3%A7%C3%A3o-de-dados-de-uma-layer-do-QGIS)

[3. Configuração do Grid de Interpolação](https://github.com/gustavowillam/SmartMapPlugin/wiki/3.-Configura%C3%A7%C3%A3o-do-Grid-de-Interpola%C3%A7%C3%A3o)

[4. Interpolação utilizando Krigagem Ordinária](https://github.com/gustavowillam/SmartMapPlugin/wiki/4.-Interpola%C3%A7%C3%A3o-utilizando-Krigagem-Ordin%C3%A1ria)

* [Ajuste do Semivariograma](https://github.com/gustavowillam/SmartMapPlugin/wiki/4.-Interpola%C3%A7%C3%A3o-utilizando-Krigagem-Ordin%C3%A1ria#ajuste-do-semivariograma)

* [Validação Cruzada](https://github.com/gustavowillam/SmartMapPlugin/wiki/4.-Interpola%C3%A7%C3%A3o-utilizando-Krigagem-Ordin%C3%A1ria#valida%C3%A7%C3%A3o-cruzada)

* [Mapa Interpolado](https://github.com/gustavowillam/SmartMapPlugin/wiki/4.-Interpola%C3%A7%C3%A3o-utilizando-Krigagem-Ordin%C3%A1ria#mapa-interpolado)

* [Parâmetros Salvos](https://github.com/gustavowillam/SmartMapPlugin/wiki/4.-Interpola%C3%A7%C3%A3o-utilizando-Krigagem-Ordin%C3%A1ria#par%C3%A2metros-salvos)

[5. Interpolação utilizando Machine Learning](https://github.com/gustavowillam/SmartMapPlugin/wiki/5.-Interpola%C3%A7%C3%A3o-utilizando-Machine-Learning)

* [Geração do Modelo SVM (Support Vector Machine)](https://github.com/gustavowillam/SmartMapPlugin/wiki/5.-Interpola%C3%A7%C3%A3o-utilizando-Machine-Learning/#Gera%C3%A7%C3%A3o-do-Modelo-Support-Vector-Machine)

* [Validação Cruzada](https://github.com/gustavowillam/SmartMapPlugin/wiki/5.-Interpola%C3%A7%C3%A3o-utilizando-Machine-Learning/#valida%C3%A7%C3%A3o-cruzada)

* [Mapa Interpolado](https://github.com/gustavowillam/SmartMapPlugin/wiki/5.-Interpola%C3%A7%C3%A3o-utilizando-Machine-Learning/#Mapa-Interpolado)

* [Seleção de Variáveis](https://github.com/gustavowillam/SmartMapPlugin/wiki/5.-Interpola%C3%A7%C3%A3o-utilizando-Machine-Learning#Sele%C3%A7%C3%A3o-de-Vari%C3%A1veis)


[6. Geração de Zonas de Manejo](https://github.com/gustavowillam/SmartMapPlugin/wiki/6.-Gera%C3%A7%C3%A3o-de-Zonas-de-Manejo)

* [Seleção de Variáveis para gerar Zonas de Manejo](https://github.com/gustavowillam/SmartMapPlugin/wiki/6.-Gera%C3%A7%C3%A3o-de-Zonas-de-Manejo/#Sele%C3%A7%C3%A3o-de-Vari%C3%A1veis-para-gerar-Zonas-de-Manejo)

* [Cálculo do número ideal de Zonas de Manejo](https://github.com/gustavowillam/SmartMapPlugin/wiki/6.-Gera%C3%A7%C3%A3o-de-Zonas-de-Manejo/#C%C3%A1lculo-do-n%C3%BAmero-ideal-de-Zonas-de-Manejo)

* [Mapa Interpolado de Zonas de Manejo](https://github.com/gustavowillam/SmartMapPlugin/wiki/6.-Gera%C3%A7%C3%A3o-de-Zonas-de-Manejo/#Mapa-Interpolado-de-Zonas-de-Manejo) 

[7. Sobre o Smart-Map](https://github.com/gustavowillam/SmartMapPlugin/wiki/7.-Sobre-o-Smart-Map)
