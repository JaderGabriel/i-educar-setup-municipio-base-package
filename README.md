# Setup município base

Provisionamento genérico de município no i-Educar: BNCC, calendário, perfis, turmas, auditoria e tipos de boletim.

Composer: `buriti/i-educar-setup-municipio-base-package`

## Para que serve

Acelera a implantação de uma rede do zero com um fluxo completo e reutilizável de estruturas pedagógicas e administrativas padrão.

## Desenho de funções

| Função | Entrega |
| --- | --- |
| Estrutura BNCC | Base curricular inicial |
| Calendário letivo | Marcos anuais da rede |
| Perfis e acessos | Tipos de usuário iniciais |
| Turmas e estrutura escolar | Esqueleto operacional |
| Auditoria e boletins | Tipos e parâmetros de avaliação |

## Quem usa

- Equipe de implantação
- Administradores SME

## Integrações

- Setup package (comandos)
- Núcleo i-Educar

## Compatibilidade

| Produto | Versão |
| --- | --- |
| **i-Educar** | **2.12.x** |
| **i-Diário** | Portabilis i-Diário (API / SSO do núcleo) |
| Pacote | `1.0.1` |

Declarado em `composer.json` → `extra.ieducar` / `extra.idiario`.

## Documentação

| Documento | Uso |
| --- | --- |
| `INSTALL.md` / `docs/` | Instalação e detalhe técnico (quando existir) |

---

Licença: **GPL-2.0-or-later** · Organização [i-Educar](https://github.com/i-Educar)
