# TP1 – Injection de dépendances avec Spring (XML, Annotations & Mini Framework)

**Réalisé par :** Habbouba Maria

## 📋 Description

Ce TP porte sur le concept d'**injection de dépendances (DI - Dependency Injection)** avec le framework Spring. Il est composé de deux parties :

1. **`tp1-injection`** : mise en œuvre de l'injection de dépendances via trois approches :
   - Instanciation manuelle des objets (sans Spring)
   - Configuration par fichier **XML** (`applicationContext.xml`)
   - Configuration par **annotations** Spring (`@Component`, `@Autowired`)

2. **`tp1-mini-framework`** : implémentation d'un **mini framework d'injection de dépendances** développé "from scratch", reproduisant le fonctionnement interne de Spring (lecture de configuration XML/annotations, création dynamique des beans via réflexion Java).

## 🛠️ Technologies utilisées

- Java
- Spring Framework (Core / Context)
- Maven
- Réflexion Java (`java.lang.reflect`)

## 📁 Structure du projet

```
tp1-injection/
├── src/main/java/ma/enset/
│   ├── dao/              → IDao, DaoImpl, DaoImplV2
│   ├── metier/            → IMetier, MetierImpl (couche métier)
│   └── presentation/       → Classes de test (Pres1, Pres2, PresSpringXML, PresSpringAnnotations)
└── src/main/resources/
    └── applicationContext.xml

tp1-mini-framework/
├── src/main/java/ma/enset/
│   ├── app/               → Exemple d'application utilisant le mini framework
│   └── framework/
│       ├── annotations/    → Annotations personnalisées (@Component, @Autowired)
│       └── context/        → Cœur du mini framework (ApplicationContext, BeanDefinition...)
└── src/main/resources/
    └── beans.xml
```

## ⚙️ Concepts clés

- **Couplage faible** entre la couche métier (`MetierImpl`) et la couche d'accès aux données (`DaoImpl`) grâce à l'interface `IDao`
- **Injection par setter** via le tag `<property>` dans la configuration XML
- **Injection par annotations** avec `@Component` et `@Autowired`
- Compréhension du fonctionnement interne d'un conteneur IoC (Inversion of Control) en le recréant soi-même

## ▶️ Exécution

```bash
cd tp1-injection
mvn clean install
# Exécuter une des classes de présentation (Pres1, PresSpringXML, PresSpringAnnotations...)
```

```bash
cd tp1-mini-framework
mvn clean install
```

