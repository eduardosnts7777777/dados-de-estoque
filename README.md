import matplotlib.pyplot as plt

# 1. Gráfico de Linha - Tendência de Estoque Diário
dias = [1, 2, 3, 4, 5, 6, 7]
estoque = [100, 95, 110, 105, 120, 115, 130]

plt.plot(dias, estoque, color='#2E8B57', marker='o', linestyle='-', linewidth=2)  # verde escuro
plt.title("Tendência de Estoque Diário", fontsize=12)
plt.xlabel("Dia")
plt.ylabel("Quantidade em Estoque")
plt.grid(True, linestyle='--', alpha=0.5)
plt.show()


# 2. Gráfico de Barras - Comparação de Produtos
produtos = ['Teclado', 'Mouse', 'Monitor', 'Webcam']
quantidades = [50, 75, 30, 60]
cores = ['#E67E22', '#9B59B6', '#1F618D', '#27AE60']  # laranja, roxo, azul escuro, verde

plt.bar(produtos, quantidades, color=cores)
plt.title("Comparação de Estoque por Produto", fontsize=12)
plt.xlabel("Produto")
plt.ylabel("Quantidade")
for i, valor in enumerate(quantidades):
    plt.text(i, valor + 2, str(valor), ha='center', fontsize=9)
plt.show()


# 3. Gráfico de Pizza - Proporção de Categorias
categorias = ['Eletrônicos', 'Vestuário', 'Alimentos']
valores = [15000, 8000, 5000]
cores_pizza = ['#3498DB', '#F39C12', '#8E44AD']  # azul, laranja, roxo

plt.pie(valores, labels=categorias, autopct='%1.1f%%', colors=cores_pizza, startangle=90)
plt.title("Proporção do Valor em Estoque por Categoria", fontsize=12)
plt.show()


# 4. Gráfico de Dispersão - Preço vs Quantidade
precos = [50, 120, 300, 80, 20]
estoque_itens = [80, 25, 10, 70, 150]
cores_pontos = ['#1ABC9C', '#E74C3C', '#9B59B6', '#F1C40F', '#2980B9']  # verde água, vermelho, roxo, amarelo, azul

plt.scatter(precos, estoque_itens, c=cores_pontos, s=80, edgecolor='black')
plt.title("Preço x Quantidade em Estoque", fontsize=12)
plt.xlabel("Preço Unitário (R$)")
plt.ylabel("Quantidade")
plt.grid(True, linestyle='--', alpha=0.5)
plt.show()
