<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Mapa conceptual interactivo sobre el impacto del IoT Edge en la Comunidad Valenciana">
    <meta name="keywords" content="IoT, Edge Computing, Smart Cities, Industria 4.0, Comunidad Valenciana">
    <meta name="author" content="José Javier Gutiérrez Gil">
    
    <title>IoT Edge Comunidad Valenciana - Mapa Conceptual Interactivo</title>
    
    <!-- Open Graph Meta Tags -->
    <meta property="og:title" content="IoT Edge en la Comunidad Valenciana">
    <meta property="og:description" content="Análisis interactivo del impacto de IoT y Edge Computing en Smart Cities e Industria 4.0">
    <meta property="og:type" content="website">
    
    <link rel="stylesheet" href="assets/css/styles.css">
    
    <!-- Favicon -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🌐</text></svg>">
</head>
<body>
    <div class="container">
        <header class="header">
            <h1 class="title">MAPA CONCEPTUAL INTERACTIVO</h1>
            <p class="subtitle">Impacto del IoT Edge en la Comunidad Valenciana</p>
            <p class="subtitle-secondary">Smart Cities e Industria 4.0</p>
        </header>
        
        <!-- Indicadores de navegación -->
        <div class="navigation-help">
            <p>💡 <strong>Interacción:</strong> Haz clic en cualquier concepto para resaltarlo y explorar las conexiones</p>
        </div>
        
        <!-- Líneas conectoras -->
        <svg class="connections-svg" viewBox="0 0 1600 900" xmlns="http://www.w3.org/2000/svg">
            <!-- Central to Marco Teorico -->
            <path d="M800 450 L400 150" class="connection-line" stroke-width="3"/>
            <!-- Central to Analisis Cuantitativo -->
            <path d="M800 450 L1200 200" class="connection-line" stroke-width="3"/>
            <!-- Central to Smart Cities -->
            <path d="M800 450 L200 350" class="connection-line" stroke-width="3"/>
            <!-- Central to Industria 4.0 -->
            <path d="M800 450 L1400 350" class="connection-line" stroke-width="3"/>
            <!-- Central to Sinergias -->
            <path d="M800 450 L450 650" class="connection-line" stroke-width="3"/>
            <!-- Central to Barreras -->
            <path d="M800 450 L1150 650" class="connection-line" stroke-width="3"/>
            <!-- Central to Recomendaciones -->
            <path d="M800 450 L800 600" class="connection-line" stroke-width="3"/>
            <!-- Politicas to Smart Cities -->
            <path d="M200 500 L200 350" class="connection-line" stroke-width="2"/>
            <!-- IoT Edge to Industria 4.0 -->
            <path d="M1400 500 L1400 350" class="connection-line" stroke-width="2"/>
        </svg>
        
        <!-- Nodo central -->
        <div class="central-node" id="central-node">
            <div class="central-icon">🎯</div>
            <h2>IoT EDGE</h2>
            <h3>Comunidad Valenciana</h3>
            <p>Transformación Digital<br>Smart Cities + Industria 4.0</p>
        </div>
        
        <!-- Conceptos principales -->
        <div class="concept-box marco-teorico" data-category="foundation">
            <div class="concept-header">
                <span class="concept-icon">📚</span>
                <h3>MARCO TEÓRICO</h3>
            </div>
            <ul class="concept-list">
                <li>Internet de las Cosas (IoT)</li>
                <li>Edge Computing</li>
                <li>Cuarta Revolución Industrial</li>
                <li>Smart Cities</li>
                <li>Industria 4.0</li>
            </ul>
            <div class="subsection">
                <h4>Base Conceptual</h4>
                <ul class="subsection-list">
                    <li>Definiciones y taxonomías</li>
                    <li>Estado del arte internacional</li>
                    <li>Marcos teóricos interdisciplinares</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box analisis-cuantitativo" data-category="analysis">
            <div class="concept-header">
                <span class="concept-icon">📊</span>
                <h3>ANÁLISIS CUANTITATIVO</h3>
            </div>
            <ul class="concept-list">
                <li>Métricas de adopción IoT</li>
                <li>Indicadores digitales CV</li>
                <li>ROI y eficiencia operativa</li>
                <li>Benchmarking regional</li>
            </ul>
            <div class="subsection">
                <h4>Metodología</h4>
                <ul class="subsection-list">
                    <li>Datos primarios y secundarios</li>
                    <li>Análisis estadístico avanzado</li>
                    <li>Comparativas europeas</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box smart-cities" data-category="public">
            <div class="concept-header">
                <span class="concept-icon">🏙️</span>
                <h3>SMART CITIES</h3>
            </div>
            <ul class="concept-list">
                <li>Valencia, Alicante, Castellón</li>
                <li>Gestión urbana inteligente</li>
                <li>Servicios ciudadanos digitales</li>
                <li>Sostenibilidad urbana</li>
            </ul>
            <div class="subsection">
                <h4>Casos de Estudio</h4>
                <ul class="subsection-list">
                    <li>Proyectos piloto municipales</li>
                    <li>Métricas de impacto ciudadano</li>
                    <li>Digitalización rural</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box politicas-publicas" data-category="public">
            <div class="concept-header">
                <span class="concept-icon">🏛️</span>
                <h3>POLÍTICAS PÚBLICAS</h3>
            </div>
            <ul class="concept-list">
                <li>Plan Digital Nacional</li>
                <li>Estrategia Digital CV</li>
                <li>Planes municipales</li>
                <li>Fondos Next Generation EU</li>
            </ul>
            <div class="subsection">
                <h4>Gobernanza Digital</h4>
                <ul class="subsection-list">
                    <li>Coordinación institucional</li>
                    <li>Regulación y normativas</li>
                    <li>Inversión pública estratégica</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box industria40" data-category="private">
            <div class="concept-header">
                <span class="concept-icon">🏭</span>
                <h3>INDUSTRIA 4.0</h3>
            </div>
            <ul class="concept-list">
                <li>Calzado (Vinalopó-Elche)</li>
                <li>Cerámica (Castellón)</li>
                <li>Textil y agroalimentario</li>
                <li>Manufactura inteligente</li>
            </ul>
            <div class="subsection">
                <h4>Transformación Digital</h4>
                <ul class="subsection-list">
                    <li>Digitalización de procesos</li>
                    <li>Casos de éxito empresariales</li>
                    <li>Cadenas de suministro 4.0</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box iot-edge" data-category="private">
            <div class="concept-header">
                <span class="concept-icon">⚡</span>
                <h3>IoT & EDGE COMPUTING</h3>
            </div>
            <ul class="concept-list">
                <li>Mantenimiento predictivo</li>
                <li>Supply Chain inteligente</li>
                <li>Control calidad automatizado</li>
                <li>Integración 5G</li>
            </ul>
            <div class="subsection">
                <h4>Aplicaciones Técnicas</h4>
                <ul class="subsection-list">
                    <li>Procesamiento distribuido</li>
                    <li>Latencia ultra-baja</li>
                    <li>Seguridad en el borde</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box sinergias" data-category="synergy">
            <div class="concept-header">
                <span class="concept-icon">🔄</span>
                <h3>SINERGIAS PÚBLICO-PRIVADAS</h3>
            </div>
            <ul class="concept-list">
                <li>Colaboración intersectorial</li>
                <li>Infraestructuras compartidas</li>
                <li>Proyectos conjuntos</li>
                <li>Fábricas urbanas inteligentes</li>
            </ul>
            <div class="subsection">
                <h4>Modelos de Integración</h4>
                <ul class="subsection-list">
                    <li>Public-Private Partnerships</li>
                    <li>Plataformas tecnológicas comunes</li>
                    <li>Ecosistemas de innovación</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box barreras" data-category="challenges">
            <div class="concept-header">
                <span class="concept-icon">⚠️</span>
                <h3>BARRERAS Y DESAFÍOS</h3>
            </div>
            <ul class="concept-list">
                <li>Limitaciones técnicas</li>
                <li>Desafíos regulatorios</li>
                <li>Ciberseguridad avanzada</li>
                <li>Resistencia organizacional</li>
            </ul>
            <div class="subsection">
                <h4>Retos Críticos</h4>
                <ul class="subsection-list">
                    <li>Interoperabilidad de sistemas</li>
                    <li>Privacidad y protección datos</li>
                    <li>Brecha digital y capacitación</li>
                </ul>
            </div>
        </div>
        
        <div class="concept-box recomendaciones" data-category="results">
            <div class="concept-header">
                <span class="concept-icon">💡</span>
                <h3>RECOMENDACIONES ESTRATÉGICAS</h3>
            </div>
            <ul class="concept-list">
                <li>Optimización de políticas</li>
                <li>Aceleración de adopción</li>
                <li>Mejora de gobernanza</li>
                <li>Marcos de colaboración</li>
            </ul>
            <div class="subsection">
                <h4>Estrategias Específicas</h4>
                <ul class="subsection-list">
                    <li>Medidas sector público</li>
                    <li>Incentivos sector privado</li>
                    <li>Plataformas colaborativas</li>
                </ul>
            </div>
        </div>
    </div>
    
    <!-- Panel de información metodológica -->
    <div class="methodology-panel" id="methodology-panel">
        <div class="methodology-content">
            <h4>🎯 <strong>Enfoque Metodológico</strong></h4>
            <div class="methodology-phases">
                <div class="phase">
                    <span class="phase-number">1</span>
                    <div class="phase-content">
                        <strong>Análisis Cuantitativo:</strong>
                        <p>Métricas de impacto IoT en ambos sectores</p>
                    </div>
                </div>
                <div class="phase">
                    <span class="phase-number">2</span>
                    <div class="phase-content">
                        <strong>Estudio Cualitativo:</strong>
                        <p>Casos de estudio, barreras y oportunidades</p>
                    </div>
                </div>
                <div class="phase">
                    <span class="phase-number">3</span>
                    <div class="phase-content">
                        <strong>Análisis Transversal:</strong>
                        <p>Sinergias y colaboración público-privada</p>
                    </div>
                </div>
                <div class="phase">
                    <span class="phase-number">4</span>
                    <div class="phase-content">
                        <strong>Propuestas Estratégicas:</strong>
                        <p>Recomendaciones para la acción pública</p>
                    </div>
                </div>
            </div>
        </div>
        <button class="panel-toggle" id="methodology-toggle" aria-label="Mostrar/Ocultar panel metodológico">📋</button>
    </div>
    
    <!-- Panel de leyenda -->
    <div class="legend-panel" id="legend-panel">
        <div class="legend-content">
            <h4><strong>📋 Estructura del Trabajo</strong></h4>
            <div class="legend-items">
                <div class="legend-item" data-category="foundation">
                    <span class="legend-color foundation"></span>
                    <span>Fundamentos Teóricos</span>
                </div>
                <div class="legend-item" data-category="public">
                    <span class="legend-color public"></span>
                    <span>Sector Público (Smart Cities)</span>
                </div>
                <div class="legend-item" data-category="private">
                    <span class="legend-color private"></span>
                    <span>Sector Privado (Industria 4.0)</span>
                </div>
                <div class="legend-item" data-category="synergy">
                    <span class="legend-color synergy"></span>
                    <span>Análisis Transversal</span>
                </div>
                <div class="legend-item" data-category="results">
                    <span class="legend-color results"></span>
                    <span>Conclusiones</span>
                </div>
            </div>
            <div class="interaction-help">
                <p><em>💡 Haz clic en cualquier concepto para explorarlo</em></p>
            </div>
        </div>
        <button class="panel-toggle" id="legend-toggle" aria-label="Mostrar/Ocultar leyenda">🗂️</button>
    </div>
    
    <!-- Footer académico -->
    <footer class="academic-footer">
        <div class="footer-content">
            <div class="author-info">
                <h5>👨‍🎓 Autor</h5>
                <p>José Javier Gutiérrez Gil</p>
                <p>Universitat de València</p>
            </div>
            <div class="project-info">
                <h5>📚 Proyecto Académico</h5>
                <p>Máster en [Nombre del Máster]</p>
                <p>Año 2025</p>
            </div>
            <div class="contact-info">
                <h5>📧 Contacto</h5>
                <p>jogugil@gmail.com</p>
                <a href="https://github.com/[tu-usuario]/iot-edge-comunidad-valenciana" target="_blank" rel="noopener">
                    📂 Ver en GitHub
                </a>
            </div>
        </div>
    </footer>

    <!-- 🧠 Bloque añadido de licencias y protección de idea -->
    <div class="license-section" style="margin-top: 2em; border-top: 1px solid #ccc; padding-top: 1em; text-align: center; font-size: 0.95em;">
        <h4>🧠 Licencia y Protección de la Idea</h4>
        <p>
            La arquitectura, concepto y desarrollo descritos en este proyecto representan una idea original de
            <strong>José Javier Gutiérrez Gil (FaasioFlex)</strong>, registrada públicamente mediante su publicación en este repositorio.
        </p>
        <p>
            Cualquier uso, reproducción o derivación sin autorización expresa será considerado una infracción de los derechos de autor y propiedad intelectual aplicables.
        </p>
        <p>
            El código fuente está licenciado bajo la
            <a href="http://www.apache.org/licenses/LICENSE-2.0" target="_blank">Apache License 2.0</a>,
            y los documentos, mapas y gráficos bajo
            <a href="https://creativecommons.org/licenses/by-nc/4.0/" target="_blank">Creative Commons BY-NC 4.0</a>.
        </p>
        <p>
            🕓 Registro de autoría verificado mediante commit fechado en GitHub y plataforma SafeCreative.<br>
            © 2025 José Javier Gutiérrez Gil (FaasioFlex) — Todos los derechos reservados.
        </p>
        <div style="margin-top: 1em;">
            <a href="http://www.apache.org/licenses/LICENSE-2.0" target="_blank" rel="noopener">
                <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0">
            </a>
            <a href="https://creativecommons.org/licenses/by-nc/4.0/" target="_blank" rel="noopener">
                <img src="https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg" alt="License: CC BY-NC 4.0">
            </a>
        </div>
    </div>

    <script src="assets/js/main.js"></script>
</body>
</html>
come to the SAAS_IA wiki!
