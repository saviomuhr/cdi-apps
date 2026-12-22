# CDI Apps

Apps publicados pelo GitHub Pages (e no Vercel, projeto `cdi-apps`, que publica este mesmo repositório) para instalar no tablet pelo Chrome.

- `ancoragem/ilhabela/`: Plano de Ancoragem para Andaime, um app para as 9 unidades (seletor de unidade no plano; módulo em lista na Ilhabela e digitável nas demais), gerado por `build_ancoragem.py` (pasta `build/web/Ancoragem/`). O endereço continua o mesmo para os apps instalados atualizarem.
- `rdc/ilhabela/`: RDC Daily Report de Fabric Maintenance, gerado por `build.py` (pasta `build/web/RDC/`). Um app só para todas as unidades (seletor no cabeçalho); o endereço continua `ilhabela/` para não quebrar os apps já instalados.
- `execution-report/ilhabela/`: Execution Report de Fabric Maintenance (avulso, FPSO Cidade de Ilhabela), gerado por `build_reports.py` (pasta `build/web/ExecutionReport/`).
- `rdc-pintura/ilhabela/`: RDC Pintura, gerado por `build.py` (pasta `build/web/RDC_Pintura/`). Mesmo seletor de unidade.

Para atualizar, copie a pasta gerada pelo build para cá e publique. O app instalado baixa a versão nova na próxima abertura com internet.
