# Exercice : Mini Framework de Tests (Introspection Java)

## Contexte

Les frameworks de tests comme JUnit reposent sur la Reflection pour découvrir
automatiquement les méthodes de test sans que le développeur ait à les enregistrer
manuellement. Dans cet exercice, vous allez implémenter le cœur de ce mécanisme.

## Objectif

Implémenter la méthode `run(Class<?> testClass)` dans la classe `TestRunner`.

Cette méthode doit :

1. **Instancier** la classe reçue en paramètre via son constructeur sans argument
2. **Découvrir** toutes les méthodes annotées `@Test` (annotation fournie)
3. **Invoquer** chaque méthode découverte
4. **Capturer** les exceptions pour distinguer succès et échec
5. **Retourner** une `List<TestResult>` avec un résultat par méthode `@Test` trouvée

## Fichiers fournis

| Fichier | Rôle | À modifier ? |
|---|---|---|
| `Test.java` | Annotation `@Test` avec attribut `description` | Non |
| `TestResult.java` | POJO résultat (methodName, description, passed, errorMessage) | Non |
| `SampleTests.java` | Classe de tests factices (4 méthodes `@Test`) | Non |
| `Main.java` | Lance le runner sur `SampleTests` et affiche le rapport | Non |
| **`TestRunner.java`** | **Contient les TODO — c'est ici que vous travaillez** | **Oui** |

## Sortie attendue

En lançant `mvn exec:java` ou Main (dans l'IDE) avec une implémentation correcte :

```
=== Rapport de Tests : SampleTests ===

[PASS] testAddition                    - Addition simple : 1 + 1 doit valoir 2
[PASS] testStringLength                - Longueur de la chaîne "hello" vaut 5
[PASS] testListNotNull                 - Une ArrayList vide n'est pas nulle
[FAIL] testIntentionalFailure          - (aucune description)
       Erreur : Ce test échoue intentionnellement

Résultat : 3 réussi(s), 1 échoué(s), 4 au total
```

> L'ordre des méthodes peut varier (la Reflection ne garantit pas l'ordre de déclaration).

### Exceptions à traiter dans le bloc `try/catch`

| Exception | Signification | Action |
|---|---|---|
| `InvocationTargetException` | Le corps du test a levé une exception | Test **échoué** — récupérer `e.getCause().getMessage()` |
| `IllegalAccessException` | La méthode n'est pas accessible | Test **échoué** — enregistrer le message |

