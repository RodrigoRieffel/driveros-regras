# driveros-regras

Regras de leitura do farol do DriverOS Pro. O app baixa
`regras_leitura.json` daqui no maximo a cada 6 horas.

- So tem padroes de leitura (ex.: "N min • N km"). Nenhum dado de motorista.
- O app so aceita uma versao MAIOR que a que ja tem, com expressoes validas
  e que leiam certo as ofertas de exemplo embutidas nele. Senao ignora.
- A fonte das regras e o app (`lib/core/leitura_oferta.dart`, copia em
  `regras/regras_leitura.json`). Mude la, rode os testes e copie para ca.
