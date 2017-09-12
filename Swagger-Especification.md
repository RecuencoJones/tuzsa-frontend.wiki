```YAML
swagger: '2.0'
info:
  description: Application to check schedules for Avanza buses in Zaragoza
  version: 1.0.0
  title: Appvanza
host: 'localhost:3000'
basePath: /api
tags:
  - name: stop
    description: Operations related to stops
schemes:
  - http
paths:
  /stops:
    get:
      tags:
        - stop
      summary: Get bus stops
      operationId: getStops
      produces:
        - application/json
      responses:
        '200':
          description: Ok
          schema:
            type: array
            items:
              $ref: '#/definitions/StopInfo'
  '/stops/{stopId}':
    get:
      tags:
        - stop
      summary: Get schedules for a given bus stop
      operationId: getStopSchedule
      parameters:
        - name: stopId
          description: ID of stop to retrieve schedules from
          in: path
          required: true
          type: string
      produces:
        - application/json
      responses:
        '200':
          description: Ok
          schema:
            $ref: '#/definitions/StopSchedule'
definitions:
  StopInfo:
    type: object
    properties:
      id:
        type: string
      title:
        type: string
      lines:
        type: array
        description: List of Bus Lines assigned to stop
        items:
          type: string
      icon:
        type: string
  StopSchedule:
    allOf:
      - $ref: '#/definitions/StopInfo'
      - properties:
          schedule:
            type: array
            description: List of schedules for stop
            items:
              $ref: '#/definitions/LineSchedule'
  LineSchedule:
    type: object
    properties:
      id:
        type: string
      for:
        description: Destination of line
        type: string
      times:
        type: array
        items:
          type: number
```