# Projeto de consumir API
import streamlit as st
import requests

st.title("Cotação de Moedas - AwesomeAPI")

# Mensagem de boas-vindas em Markdown
st.markdown("""
## 👋 Bem-vindo ao Verificador de Cotações!

Este aplicativo utiliza a **AwesomeAPI** para fornecer cotações em tempo real de moedas como **Dólar, Euro, Bitcoin** e **Libra Esterlina** em relação ao **Real Brasileiro (BRL)**.

### 📈 Como usar:
1. Selecione a moeda desejada no menu suspenso.
2. Clique no botão **"Buscar cotação"**.
3. Veja os detalhes como: cotação atual, variação do dia, alta e baixa.


