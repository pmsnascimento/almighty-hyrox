English: [README.md](README.md)

# Almighty Hyrox

## Cronometra cada corrida e estação de uma prova Hyrox

Uma aplicação para relógios Garmin com o plano da prova e as cargas das estações incluídos. Tudo corre no relógio.

fenix e Forerunner · Sem conta · Sem anúncios nem telemetria

## Capturas de ecrã

![Ecrã de corrida](docs/screenshots/pt/04-run.png) ![Ecrã de estação](docs/screenshots/pt/05-station.png) ![Ponto do modo Auto](docs/screenshots/pt/12-auto-manual.png)

## O que resolve

Os perfis de corrida não conhecem a prova, e as cargas das categorias confundem-se facilmente a meio da competição. A estação seguinte e a sua carga ficam no ecrã: START pausa, LAP avança.

## Como funciona

1. O modo e a categoria são escolhidos uma vez, antes da partida.
2. Uma prova são 8 x (1 km de corrida + estação); o HIIT são 8 rondas cronometradas.
3. O GPS funciona apenas nas corridas (é uma definição).
4. O Garmin Connect recebe uma volta por corrida e por estação.

## Funcionalidades

- **Três modos**: Hyrox, Hybrid e HIIT.
- **Anel da prova**: cores quentes nas corridas, frias nas estações.
- **Modo Auto**: deteção de mudança opcional e experimental; menos precisa em recinto fechado.
- **Sensores**: pulso, banda de peito, sensor de passada ou Stryd.
- **Histórico**: parciais dos últimos 10 resultados de cada modo.
- **Retomar**: uma prova interrompida pode continuar.

## Privacidade e dados

Os resultados e as definições ficam no relógio. Só sai do relógio a atividade guardada no Garmin Connect. A aplicação não procura atualizações; estas chegam pela loja Garmin Connect IQ.

## Obter

- [Loja Garmin Connect IQ](https://apps.garmin.com/apps/e4c3d5c0-0591-44fc-b5ef-c2ec73e80ae3)
- Manuais: [English](docs/manual.md) · [Português](docs/manual.pt.md)
- Relógios: fenix 6X Pro, Forerunner 55, 255, 255 Music, 255S, 255S Music e 265
- Inglês e português (Portugal); no Forerunner 55 apenas inglês
- Para começar: escolher modo e tipo, esperar por GPS OK, START e depois LAP no fim de cada segmento

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

Monkey C · Connect IQ
