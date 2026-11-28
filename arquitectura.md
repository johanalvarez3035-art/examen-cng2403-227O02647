$md = @'

\# Arquitectura propuesta en clúster (Kubernetes)



Esquema para trasladar el Portal de análisis comercial a un clúster con un plano de control, dos nodos de trabajo, tres réplicas del portal y un servicio que distribuye el tráfico.



\## Estado normal



\~\~\~

&#x20;                     Usuarios

&#x20;                        |

&#x20;                        v

&#x20;           +---------------------------+

&#x20;           |  Service (balanceador)    |

&#x20;           |  reparte el tráfico       |

&#x20;           +---------------------------+

&#x20;              |           |           |

&#x20;              v           v           v

&#x20;  +-----------------------+   +-----------------------+

&#x20;  |   Nodo de trabajo 1   |   |   Nodo de trabajo 2   |

&#x20;  |                       |   |                       |

&#x20;  |  \[Réplica 1] portal   |   |  \[Réplica 3] portal   |

&#x20;  |  \[Réplica 2] portal   |   |                       |

&#x20;  +-----------------------+   +-----------------------+

&#x20;              ^                           ^

&#x20;              |                           |

&#x20;  +---------------------------------------------------+

&#x20;  |              Plano de control                     |

&#x20;  |  API Server | Scheduler | Controller Manager | etcd |

&#x20;  +---------------------------------------------------+

\~\~\~



\## Falla de un nodo



Si el Nodo de trabajo 1 falla, sus réplicas dejan de responder. El plano de control detecta que el nodo no está disponible y el Scheduler reubica las réplicas 1 y 2 en el Nodo de trabajo 2, que tiene capacidad disponible. El Service deja de enviar tráfico al nodo caído y lo dirige solo a las réplicas sanas.



\~\~\~

&#x20;                     Usuarios

&#x20;                        |

&#x20;                        v

&#x20;           +---------------------------+

&#x20;           |  Service (balanceador)    |

&#x20;           +---------------------------+

&#x20;                          |

&#x20;                          v

&#x20;  +-----------------------+   +-----------------------+

&#x20;  |  Nodo de trabajo 1    |   |  Nodo de trabajo 2    |

&#x20;  |       (CAÍDO)         |   |                       |

&#x20;  |                       |   |  \[Réplica 3] portal   |

&#x20;  |  X Réplica 1 -------------> \[Réplica 1] reubicada |

&#x20;  |  X Réplica 2 -------------> \[Réplica 2] reubicada |

&#x20;  +-----------------------+   +-----------------------+

\~\~\~



\## Resultado



El portal sigue disponible con las tres réplicas funcionando en el Nodo de trabajo 2 mientras se recupera el Nodo de trabajo 1. Cuando el nodo vuelve, el clúster puede volver a repartir las réplicas entre ambos nodos.

'@

\[System.IO.File]::WriteAllText("$PWD\\arquitectura.md", $md)

