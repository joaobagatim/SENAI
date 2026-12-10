# Testes de Incerteza em Sistemas com IA

Trabalho da disciplina **Qualidade e Teste de Software** (Prof. MSc. Hugo Menezes Barra), baseado na apostila
*Testes de Incerteza em Sistemas com Inteligência Artificial*.

Um comitê (Deep Ensemble) de 5 redes neurais classifica clientes em Baixo Risco (classe 0) ou Alto Risco (classe 1).
Quando o comitê fica inseguro (entropia alta), o caso vai para **revisão humana** em vez de ser decidido automaticamente.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `model_ensemble.py` | Comitê de 5 redes com quantificação de incerteza (versão ajustada, V3) |
| `sim_producao.py` | Simulação com os 3 clientes: padrão, fronteira e anômalo |
| `test_incerteza.py` | Suíte de testes da apostila (3 testes) |
| `relatorio/` | Relatório técnico em PDF |

## Passo a passo

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install numpy scikit-learn pytest

python sim_producao.py           # simulação
pytest -v                        # testes
```

## Ajustes em relação à apostila

O modelo é o do Passo 2 da apostila com dois ajustes:

1. regularização L2 (`alpha`) 10 vezes menor;
2. descarte dos pontos de ancoragem que caem a menos de 1,0 de algum dado real.

Com eles, os 3 testes passam:

```
test_incerteza.py::test_baixa_incerteza_em_dados_conhecidos PASSED
test_incerteza.py::test_alta_incerteza_e_abstencao_em_dados_ood PASSED
test_incerteza.py::test_consistencia_incerteza_epistemica PASSED
```

Ambiente: Python 3.13 · numpy 2.5.5 · scikit-learn 1.10.0 · pytest 9.2.0
