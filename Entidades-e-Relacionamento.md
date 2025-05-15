# Entidades do Sistema

- **Produto**
  - id (Long)
  - nome (String)
  - quantidade (Integer)
  - categoria (Categoria)
  - fornecedor (Fornecedor)

- **Categoria**
  - id (Long)
  - nome (String)

- **Fornecedor**
  - id (Long)
  - nome (String)
  - cnpj (String)

> As entidades são mapeadas via JPA com relacionamentos `@ManyToOne` e `@OneToMany` onde necessário.
