* Pantalla final (pre-cálculo)
|Variable	|Nombre	|Tipo	|Restricciones	|R/O|
|---|---|---|---|---|
|	|Intereses	|Apartado\*\*	|	|O|
|intNetos		|\Intereses netos	|Double	|>=0	|R si “Intereses brutos” ausente|
|intBrutos		|\Intereses brutos	|Double	|>=0	|R si “Intereses netos” y “Intereses retenidos”|
|intReten		|\Intereses retenidos	|Double	|>=0	|R si “Intereses brutos” ausente|
|	|Donaciones	|Apartado\*\*	|	|O|
|donacion		|\Total donado	|Double	|>=0	|R|
|tiempo		|Más de 3 años donando?	|boolean	|boolean	|O|
|	|Deducciones estatales	|Apartado\*\*	|	|O|
|deduccEst		|\Deducciones	|Double	|>=0	|R|
|	|Deducciones autonómicas	|Apartado\*\*	|	|O|
|deduccAut		|\Deducciones	|Double	|>=0	|R|
|mov	|Movilidad geográfica	|Boolean	|boolean	|O|
|	|Otros gastos deducibles	|Apartado\*\*	|	|O|
|deducibles		|\Gastos deducibles	|Double	|>=0	|R|
\*\* Podría ser un botón que abriese una sub-página
#+BEGIN_QUOTE
intBrutos = intReten + intNetos
#+END_QUOTE