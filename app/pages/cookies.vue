<script setup lang="ts">
import { LEGAL } from '~/content/legal'

// Left indexable on purpose: it is the privacy policy that Google's brand verification and the
// App Store listing point to.
useHead({ title: 'Cookies y privacidad' })
useSeoMeta({
  description:
    'Qué cookies y almacenamiento local usan la web y la app de Contrarreloj, qué datos se publican en el ranking, cómo eliminar tu cuenta y cómo cambiar tu elección.',
})

const consent = useConsent()

const STATUS_TEXT = {
  unset: 'todavía no has elegido',
  accepted: 'has aceptado la analítica',
  rejected: 'has rechazado la analítica',
} as const

const storage = [
  {
    name: 'Sesión de Firebase Authentication (IndexedDB y localStorage, claves «firebase…»)',
    purpose: 'Mantener tu sesión iniciada con Google.',
    kind: 'Técnico, imprescindible',
    duration: 'Hasta que cierres sesión',
  },
  {
    name: 'contrarreloj.consent (localStorage)',
    purpose: 'Recordar si aceptaste o rechazaste la analítica.',
    kind: 'Técnico, imprescindible',
    duration: '24 meses',
  },
  {
    name: 'contrarreloj.muted (localStorage)',
    purpose: 'Recordar que has silenciado el sonido.',
    kind: 'Preferencia que tú eliges',
    duration: 'Hasta que lo cambies',
  },
  {
    name: 'contrarreloj.questions.v1 (localStorage)',
    purpose: 'Guardar las preguntas una hora para no volver a descargarlas en cada partida.',
    kind: 'Técnico, imprescindible',
    duration: '1 hora',
  },
  {
    name: 'contrarreloj.seen.v1 (localStorage)',
    purpose:
      'Recordar qué preguntas has visto en este dispositivo para repetirlas lo menos posible. Guarda solo los identificadores de las preguntas y cuántas veces se han mostrado; no se envía a ningún sitio.',
    kind: 'Funcional, solo en tu dispositivo',
    duration: 'Hasta que borres los datos del navegador',
  },
  {
    name: '_ga y _ga_<identificador> (cookies de Google Analytics)',
    purpose: 'Distinguir visitas y medir el uso del juego de forma estadística.',
    kind: 'Analítica, solo si aceptas',
    duration: '2 años',
  },
]

// What the iPhone and iPad app keeps on the device (the app's own privacy screen says the same).
const appStorage = [
  {
    name: 'Sesión de Firebase Authentication (llavero del dispositivo)',
    purpose: 'Mantener tu sesión iniciada con Apple o con Google.',
    kind: 'Técnico, imprescindible',
    duration: 'Hasta que cierres sesión o elimines tu cuenta',
  },
  {
    name: 'contrarreloj.consent',
    purpose: 'Recordar si aceptaste o rechazaste la analítica.',
    kind: 'Técnico, imprescindible',
    duration: '24 meses',
  },
  {
    name: 'contrarreloj.muted',
    purpose: 'Recordar que has silenciado el sonido.',
    kind: 'Preferencia que tú eliges',
    duration: 'Hasta que lo cambies',
  },
  {
    name: 'Copia de las preguntas',
    purpose: 'Guardarlas un día para no volver a descargarlas en cada partida.',
    kind: 'Técnico, imprescindible',
    duration: '24 horas',
  },
  {
    name: 'contrarreloj.seen.v1',
    purpose:
      'Recordar qué preguntas has visto en este dispositivo para repetirlas lo menos posible. Guarda solo los identificadores de las preguntas y cuántas veces se han mostrado; no se envía a ningún sitio.',
    kind: 'Funcional, solo en tu dispositivo',
    duration: 'Hasta que desinstales la app',
  },
  {
    name: 'contrarreloj.hiddenPlayers',
    purpose: 'Los jugadores del ranking que has decidido ocultar. No se envía a ningún sitio.',
    kind: 'Preferencia que tú eliges',
    duration: 'Hasta que los vuelvas a mostrar o desinstales la app',
  },
  {
    name: 'Identificador de Firebase Analytics',
    purpose: 'Distinguir instalaciones y medir el uso del juego de forma estadística.',
    kind: 'Analítica, solo si aceptas',
    duration: 'Hasta que rechaces la analítica o desinstales la app',
  },
]
</script>

<template>
  <main id="main" tabindex="-1" class="policy">
    <header>
      <h1 class="policy__title">Política de cookies y privacidad</h1>
      <p class="policy__meta">Última actualización: {{ LEGAL.lastUpdated }}</p>
    </header>

    <section aria-labelledby="alcance">
      <h2 id="alcance">A qué se aplica</h2>
      <p>
        Esta política cubre la web contrarreloj-quiz.com y la app de Contrarreloj para iPhone y
        iPad. Las dos comparten el mismo ranking y la misma cuenta de jugador. Donde algo cambia
        según uses la web o la app, se dice expresamente.
      </p>
    </section>

    <section aria-labelledby="quien">
      <h2 id="quien">Quién es el responsable</h2>
      <p>{{ LEGAL.owner }}.</p>
      <LegalContact />
    </section>

    <section aria-labelledby="que-guardamos">
      <h2 id="que-guardamos">Qué guardamos en tu dispositivo</h2>
      <h3>En la web</h3>
      <p>
        Contrarreloj usa cookies y almacenamiento local del navegador. Lo imprescindible para que el
        juego funcione no necesita tu permiso. La analítica solo se activa si la aceptas.
      </p>
      <p>
        Además, el juego recuerda en tu dispositivo qué preguntas has visto para no repetírtelas
        enseguida. Ese dato no sale de tu navegador y puedes borrarlo en cualquier momento desde los
        ajustes de datos del sitio.
      </p>
      <div class="table-wrap">
        <table class="policy__table">
          <caption class="sr-only">
            Cookies y almacenamiento que usa Contrarreloj
          </caption>
          <thead>
            <tr>
              <th scope="col">Nombre</th>
              <th scope="col">Para qué sirve</th>
              <th scope="col">Tipo</th>
              <th scope="col">Duración</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in storage" :key="item.name">
              <th scope="row">{{ item.name }}</th>
              <td>{{ item.purpose }}</td>
              <td>{{ item.kind }}</td>
              <td>{{ item.duration }}</td>
            </tr>
          </tbody>
        </table>
      </div>
      <h3>En la app para iPhone y iPad</h3>
      <p>
        La app no usa cookies. Guarda en tu dispositivo lo imprescindible para funcionar. Lo que no
        es imprescindible, la analítica, solo se activa si la aceptas. Todo lo que se guarda solo en
        tu dispositivo se borra al desinstalar la app.
      </p>
      <div class="table-wrap">
        <table class="policy__table">
          <caption class="sr-only">
            Datos que guarda la app de Contrarreloj en tu dispositivo
          </caption>
          <thead>
            <tr>
              <th scope="col">Nombre</th>
              <th scope="col">Para qué sirve</th>
              <th scope="col">Tipo</th>
              <th scope="col">Duración</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in appStorage" :key="item.name">
              <th scope="row">{{ item.name }}</th>
              <td>{{ item.purpose }}</td>
              <td>{{ item.kind }}</td>
              <td>{{ item.duration }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <section aria-labelledby="login">
      <h2 id="login">Iniciar sesión con Google o con Apple</h2>
      <p>
        El modo competitivo requiere iniciar sesión con tu cuenta de Google, en la web y en la app,
        o con tu Apple ID, solo en la app, mediante Firebase Authentication. Para recordar tu
        sesión, Firebase guarda datos técnicos en tu navegador o en el llavero de tu dispositivo. Es
        almacenamiento imprescindible para prestar el servicio que solicitas, por eso no necesita tu
        consentimiento y
        <strong>no depende de que aceptes la analítica</strong>.
      </p>
      <p>
        Al iniciar sesión, Google o Apple tratan tus datos según su propia política de privacidad.
        Nosotros recibimos tu nombre, tu correo electrónico, un identificador de usuario y, con
        Google, tu foto de perfil. Firebase Authentication guarda estos datos para gestionar tu
        cuenta. Solo el nombre, la foto y las puntuaciones se publican en el ranking: el correo no
        se muestra ni se usa para nada más. No recibimos tu contraseña.
      </p>
      <p>
        Con Apple puedes ocultar tu correo electrónico: en ese caso solo recibimos una dirección
        privada de Apple. Apple nos da tu nombre únicamente la primera vez que entras.
      </p>
    </section>

    <section aria-labelledby="google">
      <h2 id="google">Datos de tu cuenta de Google</h2>
      <p>
        Esto es lo que hace Contrarreloj con los datos que recibe de Google cuando entras con tu
        cuenta, en la web o en la app.
      </p>
      <ul>
        <li>
          <strong>A qué accedemos:</strong>
          a tu nombre, tu correo electrónico, tu foto de perfil y un identificador de usuario. No
          pedimos acceso a tu Gmail, tu Drive, tus contactos, tu calendario ni a ningún otro dato de
          tu cuenta.
        </li>
        <li>
          <strong>Para qué los usamos:</strong>
          para identificarte, mantener tu sesión y mostrar tu nombre y tu foto junto a tus
          puntuaciones en el ranking.
        </li>
        <li>
          <strong>Dónde se guardan:</strong>
          los datos de la cuenta, en Firebase Authentication. El nombre, la foto y el identificador
          que acompañan a tus puntuaciones, en Firestore, en la región europea. El correo no se
          guarda en el ranking.
        </li>
        <li>
          <strong>Con quién se comparten:</strong>
          no los vendemos, no los cedemos a terceros y no los usamos para publicidad. Google los
          aloja como proveedor de Firebase, y tu nombre y tu foto se ven públicamente en el ranking.
        </li>
        <li>
          <strong>Cómo borrarlos:</strong>
          los conservamos mientras mantengas tu cuenta. Para eliminarlos, sigue los pasos de «Datos
          que se publican en el ranking». También puedes retirar el acceso de Contrarreloj desde las
          <a href="https://myaccount.google.com/connections" rel="noopener">
            conexiones de tu cuenta de Google</a
          >.
        </li>
      </ul>
    </section>

    <section aria-labelledby="ranking">
      <h2 id="ranking">Datos que se publican en el ranking</h2>
      <p>
        Si juegas en modo competitivo guardamos tu identificador, tu nombre, tu foto de perfil (si
        tu cuenta tiene) y tus resultados (puntos, aciertos, fallos, preguntas pasadas, tiempo,
        dificultad y categoría).
        <strong>
          Tu nombre, tu foto y tu puntuación son visibles públicamente en el ranking, tanto en la
          web como en la app.
        </strong>
        El modo arcade no guarda nada de esto.
      </p>
      <p>
        Las fotos de perfil se cargan desde los servidores de Google, que pueden recibir tu
        dirección IP cuando se muestran.
      </p>
      <p>
        Base legal: la ejecución del servicio que solicitas al jugar en modo competitivo. Los datos
        se conservan mientras mantengas tu cuenta o tu entrada en el ranking.
      </p>
      <p>
        <strong>Cómo eliminar tu cuenta y tus puntuaciones.</strong>
        En la app, entra en Ajustes › Eliminar cuenta: te pide iniciar sesión de nuevo y borra tus
        puntuaciones del ranking y tu cuenta. Como la cuenta es la misma en la web, también
        desaparece de ella. Si solo usas la web, escríbenos al contacto indicado arriba con el
        nombre con el que apareces y las eliminaremos.
      </p>
      <p>
        También puedes ejercer tus derechos de acceso, rectificación, supresión, oposición,
        limitación y portabilidad escribiendo al contacto indicado arriba. Si crees que no hemos
        tratado bien tus datos, puedes reclamar ante la Agencia Española de Protección de Datos.
      </p>
      <p>
        <strong>Menores:</strong>
        el modo competitivo es solo para mayores de 14 años, la edad a partir de la cual en España
        se puede consentir el tratamiento de datos personales. Si eres más joven, puedes jugar en
        modo arcade, que no guarda ningún dato tuyo.
      </p>
    </section>

    <section aria-labelledby="alojamiento">
      <h2 id="alojamiento">Alojamiento y transferencias</h2>
      <p>
        El sitio se sirve con Firebase Hosting y los datos del ranking y de las preguntas se guardan
        en Firestore, en la región europea (eur3). La app se conecta a los mismos servicios
        (Firestore y Firebase Authentication). Todos son servicios de Google, que actúa como
        encargado del tratamiento. Como cualquier servidor web, Firebase Hosting puede registrar tu
        dirección IP y datos técnicos de tu visita (navegador, página solicitada, fecha) en sus
        registros de funcionamiento y seguridad.
      </p>
      <p>
        Google puede tratar datos fuera del Espacio Económico Europeo, por ejemplo en Estados
        Unidos, con las garantías que indica en sus condiciones de tratamiento de datos.
      </p>
    </section>

    <section aria-labelledby="formulario">
      <h2 id="formulario">Contacto y reportes de preguntas</h2>
      <p>
        La página de contacto y el reporte de preguntas durante una partida no envían nada desde el
        sitio ni desde la app. Lo mismo ocurre con el reporte de un jugador del ranking en la app.
        Al pulsar el botón se abre tu propio programa de correo con el texto preparado, y decides tú
        si lo envías. Ese correo sale de tu cuenta y llega a la nuestra como cualquier otro mensaje.
      </p>
      <p>
        No guardamos en el sitio ni en la app lo que escribas, ni tu correo. Lo que recibamos por
        correo se usa solo para atender tu mensaje.
      </p>
    </section>

    <section aria-labelledby="analitica">
      <h2 id="analitica">Analítica</h2>
      <h3>En la web: Google Analytics 4</h3>
      <p>
        Solo si pulsas «Aceptar» medimos las páginas que se ven y si el inicio de sesión funciona o
        falla. No enviamos tu nombre, correo ni identificador de usuario, y no usamos esos datos
        para publicidad: las señales de publicidad (ad_storage, ad_user_data y ad_personalization)
        están siempre desactivadas.
      </p>
      <p>
        Usamos Google Consent Mode v2 con todo denegado por defecto. El código de Google Analytics
        ni siquiera se descarga hasta que aceptas. Si rechazas o cambias de opinión, dejamos de
        medir y borramos las cookies de Google Analytics de este sitio. Google puede tratar estos
        datos fuera del Espacio Económico Europeo.
      </p>
      <h3>En la app: Firebase Analytics</h3>
      <p>
        La analítica está desactivada por defecto. Solo si la aceptas medimos qué pantallas se ven,
        cómo empiezan y terminan las partidas, si el inicio de sesión funciona o falla y si se
        comparte un resultado. No enviamos tu nombre, tu correo ni tu identificador de usuario, no
        usamos el identificador de publicidad (IDFA) y no te seguimos en otras apps ni webs: por eso
        la app no te pide permiso de seguimiento. Las señales de publicidad están siempre
        desactivadas.
      </p>
      <p>
        Si rechazas o cambias de opinión, dejamos de medir y borramos el identificador de analítica
        de este dispositivo. Google puede tratar estos datos fuera del Espacio Económico Europeo.
      </p>
    </section>

    <section aria-labelledby="cambiar" class="change">
      <h2 id="cambiar">Cambia tu elección</h2>
      <p>
        Puedes cambiar de opinión cuando quieras. Ahora mismo:
        <ClientOnly>
          <strong>{{ STATUS_TEXT[consent.state.value.status] }}</strong>
          <template #fallback>cargando…</template>
        </ClientOnly>
        .
      </p>
      <button type="button" class="btn btn--primary" @click="consent.reopen">
        Cambiar mi elección
      </button>
      <p>En la app, puedes cambiarla en Ajustes › Estadísticas de uso.</p>
    </section>

    <section aria-labelledby="mas">
      <h2 id="mas">Más información</h2>
      <ul>
        <li>
          <a href="https://policies.google.com/privacy" rel="noopener">
            Política de privacidad de Google
          </a>
        </li>
        <li>
          <a href="https://www.apple.com/es/legal/privacy/" rel="noopener">
            Política de privacidad de Apple
          </a>
        </li>
        <li>
          <a href="https://www.aepd.es/guias/guia-cookies.pdf" rel="noopener">
            Guía sobre el uso de cookies de la AEPD
          </a>
        </li>
      </ul>
    </section>

    <NuxtLink class="btn btn--secondary" to="/">Volver al menú</NuxtLink>
  </main>
</template>

<style scoped>
.policy {
  display: grid;
  gap: 1.75rem;
}

.policy__title {
  margin-bottom: 0.375rem;
  font-size: clamp(2.25rem, 9vw, 3.25rem);
}

.policy__meta {
  color: var(--crema-suave);
}

.policy h2 {
  margin-bottom: 0.5rem;
  font-size: 1.75rem;
}

.policy h3 {
  font-size: 1.25rem;
}

.policy section {
  display: grid;
  gap: 0.75rem;
  max-width: 65ch;
}

.table-wrap {
  overflow-x: auto;
  border-radius: var(--radius-option);
  background: var(--papel);
  color: var(--tinta);
}

.policy__table {
  width: 100%;
  min-width: 34rem;
  border-collapse: collapse;
  font-size: 0.9375rem;
}

.policy__table th,
.policy__table td {
  padding: 0.625rem 0.75rem;
  border-bottom: 1px solid var(--papel-linea);
  text-align: left;
  vertical-align: top;
}

.policy__table thead th {
  border-bottom: 3px solid var(--tinta);
}

.policy__table tbody th {
  font-weight: 700;
  overflow-wrap: anywhere;
}

.change .btn {
  justify-self: start;
}

.policy ul {
  margin: 0;
  padding-left: 1.25rem;
}

.policy li + li {
  margin-top: 0.5rem;
}
</style>
