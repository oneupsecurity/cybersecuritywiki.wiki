React:

- Look for dangerouslySetInnerHTML . Inject javascript into onclick handlers. If CSP prevents inline scripts, look for installed 3rd party libraries which might eval element attribute data. 